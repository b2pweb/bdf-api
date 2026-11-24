# b2pweb/bdf-api

Composant pour exposer des services PHP en **SOAP** et **JSON-RPC 2.0** au-dessus d'un kernel Symfony.

Une même classe de service est exposée sur plusieurs protocoles. Le WSDL (SOAP) ou le SMD (JSON-RPC) est généré à partir d'une **définition** du service. Le composant gère aussi la conversion des paramètres et des retours (tableaux ↔ objets PHP) et la sécurité (clés d'API, restriction IP).

## Sommaire

- [Installation](#installation)
- [Principe de fonctionnement](#principe-de-fonctionnement)
- [Mise en place sur Symfony](#mise-en-place-sur-symfony)
  - [1. Le kernel](#1-le-kernel)
  - [2. L'application API](#2-lapplication-api)
  - [3. Le front controller](#3-le-front-controller)
  - [4. Le service métier](#4-le-service-métier)
  - [5. La définition du service](#5-la-définition-du-service)
  - [6. Le mapping](#6-le-mapping)
  - [7. Le provider](#7-le-provider)
  - [8. Les clés d'API](#8-les-clés-dapi)
  - [9. Appeler l'API](#9-appeler-lapi)
- [Référence](#référence)

## Installation

```bash
composer require b2pweb/bdf-api
```

Prérequis :

- PHP 8.1 ou plus (testé jusqu'à 8.6)
- les extensions `soap`, `dom`, `libxml` et `simplexml`
- Symfony 5.4, 6.x, 7.x ou 8.x (`http-kernel`, `http-foundation`, `event-dispatcher`, `validator`, et `routing` / `framework-bundle` pour l'intégration décrite ci-dessous)

## Principe de fonctionnement

```
Requête HTTP
   │
   ▼
Bdf\Api\Application  (enveloppe le kernel Symfony)
   │  kernel.request   → le routeur Symfony résout la route et l'attribut "_api"
   │  kernel.api       → les listeners de l'API (clé d'API, logs…)
   │  kernel.protocol  → contrôles d'accès (clé valide, IP autorisée…)
   ▼
Protocole (SoapProtocol | JsonRpcProtocol), choisi par l'attribut de route {protocol}
   │  GET ?wsdl (SOAP) ou GET (JSON-RPC) → rendu de la carte du service (WSDL / SMD)
   │  sinon                              → appel de la méthode
   ▼
ApiServer → MappingListener (tableaux → objets) → service → MappingListener (objets → tableaux)
```

Une API se compose de :

| Élément | Rôle |
|---|---|
| **Service** | La classe PHP dont les méthodes publiques sont exposées. |
| **Définition** (`ServiceDefinition`) | Le contrat public : méthodes, paramètres et types complexes. Sert à générer le WSDL / SMD et à valider les appels. |
| **Mapping** (`ServiceMetadata`, optionnel) | Fait correspondre les types complexes à des classes PHP et applique filtres, contraintes et transformations. |
| **Provider** (`ApiProviderInterface`) | Assemble le tout : chemin de la route, nom, service, définition, listeners et options de protocole. |

## Mise en place sur Symfony

L'exemple ci-dessous expose un service `HelloService` sur `/api/{protocol}/{key}/hello`, en SOAP et en JSON-RPC, protégé par une clé d'API.

Arborescence utilisée :

```
config/api/keys.php
public/api.php
src/Api/ApiApplication.php
src/Api/Hello/HelloService.php
src/Api/Hello/HelloResponse.php
src/Api/Hello/HelloApiProvider.php
src/Api/Hello/definitions.php
src/Api/Hello/mapping.php
src/Kernel.php
```

### 1. Le kernel

Le kernel Symfony standard convient. Il doit seulement charger le `FrameworkBundle`, qui fournit les services `router`, `request_stack` et `event_dispatcher`.

Enregistrer la `ProtocolFactory` comme service est facultatif. Sans elle, l'application en crée une par défaut. La déclarer permet d'ajouter un protocole personnalisé :

```yaml
# config/services.yaml
services:
    Bdf\Api\Protocol\ProtocolFactory:
        public: true
        arguments: ['@service_container']
```

Pour un kernel minimal (micro-kernel), voir `tests/Fixtures/TestKernel.php`.

### 2. L'application API

`Bdf\Api\Application` enveloppe le kernel Symfony et prend en charge le traitement des requêtes API. Les providers doivent être enregistrés **après** le boot, car ils ajoutent leur route au routeur Symfony.

```php
<?php
// src/Api/ApiApplication.php

namespace App\Api;

use App\Api\Hello\HelloApiProvider;
use App\Kernel;
use Bdf\Api\Application;

final class ApiApplication extends Application
{
    public function __construct(string $env, bool $debug)
    {
        parent::__construct(new Kernel($env, $debug));

        $this->boot();

        // Un appel à register() par API exposée
        $this->register(new HelloApiProvider());
    }
}
```

### 3. Le front controller

`Application` remplace le kernel pour le traitement des requêtes : toutes les requêtes qu'elle reçoit sont traitées comme des appels d'API. On utilise donc un **front controller dédié**, et `public/index.php` reste celui de l'application Symfony classique.

Avec `symfony/runtime` :

```php
<?php
// public/api.php

use App\Api\ApiApplication;

require_once dirname(__DIR__).'/vendor/autoload_runtime.php';

return static fn (array $context) => new ApiApplication($context['APP_ENV'], (bool) $context['APP_DEBUG']);
```

Sans `symfony/runtime` :

```php
<?php
// public/api.php

use App\Api\ApiApplication;
use Symfony\Component\HttpFoundation\Request;

require dirname(__DIR__).'/vendor/autoload.php';

$app = new ApiApplication($_SERVER['APP_ENV'] ?? 'prod', (bool) ($_SERVER['APP_DEBUG'] ?? false));

$request = Request::createFromGlobals();
$response = $app->handle($request);
$response->send();
$app->terminate($request, $response);
```

Il reste à configurer le serveur web pour envoyer les URL `/api/*` vers `public/api.php`. Exemple avec nginx :

```nginx
location /api/ {
    try_files $uri /api.php$is_args$args;
}
```

### 4. Le service métier

Le service est une classe dont les méthodes publiques sont exposées. Il est instancié à chaque requête avec `new $serviceClass($container, $request)` :

- `$container` est le conteneur Symfony. Il donne accès aux services **publics**.
- `$request` est la requête courante, de type `Bdf\Api\ApiRequest`. Elle donne accès à la clé d'API, au protocole et à la version.

Les deux arguments sont facultatifs : un service sans constructeur fonctionne aussi.

```php
<?php
// src/Api/Hello/HelloService.php

namespace App\Api\Hello;

use Bdf\Api\ApiRequest;
use Psr\Container\ContainerInterface;

final class HelloService
{
    public function __construct(
        private readonly ContainerInterface $container,
        private readonly ApiRequest $request,
    ) {}

    public function hello(string $name): HelloResponse
    {
        if ($name === '') {
            // Le client reçoit le message de l'exception (SoapFault ou erreur JSON-RPC)
            throw new \InvalidArgumentException('name is required', 400);
        }

        return new HelloResponse(
            result: sprintf('Hello %s (from %s)', $name, $this->request->getApiKey()->getOwnerName()),
        );
    }
}
```

```php
<?php
// src/Api/Hello/HelloResponse.php

namespace App\Api\Hello;

final class HelloResponse
{
    public function __construct(
        public mixed $result = null,
        public bool $success = true,
    ) {}
}
```

### 5. La définition du service

La définition décrit le contrat public du service. Elle sert à générer le WSDL et le SMD, et à vérifier les paramètres reçus : un paramètre obligatoire absent provoque une erreur 400. Le fichier est chargé par `Bdf\Api\Definition\Loader\PhpFileLoader`, qui met à disposition la variable `$builder` :

```php
<?php
// src/Api/Hello/definitions.php

use Bdf\Api\Definition\Builder\ComplexTypeDefinitionBuilder;
use Bdf\Api\Definition\Builder\MethodDefinitionBuilder;
use Bdf\Api\Definition\Builder\ServiceDefinitionBuilder;

/** @var ServiceDefinitionBuilder $builder */
$builder
    ->name('HelloService')
    ->method('hello', function (MethodDefinitionBuilder $builder) {
        $builder->description('Dit bonjour');
        $builder->string('name', 'John'); // paramètre avec valeur par défaut, donc optionnel
        $builder->returns('HelloResponse');
    })
    ->complexType('HelloResponse', function (ComplexTypeDefinitionBuilder $builder) {
        $builder->string('result')->optional()->nillable();
        $builder->boolean('success');
    })
;
```

Types disponibles : `string`, `integer`, `long`, `float`, `double`, `boolean`, `mixed`, `object`, `rpcArray`, ou un type complexe déclaré via `parameter($name, 'MonType')` / `property($name, 'MonType')`. Le suffixe `[]` (par exemple `'HelloResponse[]'`) ou la méthode `->collection()` déclarent un tableau.

> En production, la définition peut être mise en cache avec `Bdf\Api\Definition\Loader\CacheLoader` (PSR-16) :
> `new CacheLoader('HelloService', new PhpFileLoader(...), $cache)`.

### 6. Le mapping

Le mapping est facultatif. Sans lui, les paramètres arrivent sous forme de tableaux ou scalaires, et le retour est sérialisé tel quel. Avec lui :

- les paramètres sont hydratés en objets PHP, puis filtrés et validés ;
- le retour du service est converti selon le type complexe déclaré.

```php
<?php
// src/Api/Hello/mapping.php

use App\Api\Hello\HelloResponse;
use Bdf\Api\Mapping\Builder\MethodBuilder;
use Bdf\Api\Mapping\Builder\ServiceBuilder;
use Bdf\Api\Mapping\Builder\TypeBuilder;

/** @var ServiceBuilder $builder */
$builder
    ->method('hello', function (MethodBuilder $builder) {
        $builder->string('name')->filter('Trim');
        $builder->returns('HelloResponse');
    })
    ->type('HelloResponse', HelloResponse::class, function (TypeBuilder $builder) {
        $builder->string('result');
        $builder->boolean('success');
    })
;
```

Les filtres (`filter()`), contraintes (`constraint()`) et transformateurs (`transformer()`) acceptent un nom court, résolu dans les namespaces du `Bdf\Api\Mapping\Registry` (par exemple `Trim`, `DateTime`), une instance, ou une closure. D'autres namespaces s'ajoutent avec `Registry::registerFilterNamespace()`, `registerConstraintNamespace()` et `registerTransformerNamespace()`.

### 7. Le provider

Le provider assemble l'API. Sa méthode `path()` définit le chemin de la route. Les attributs de route suivants ont un rôle particulier :

| Attribut | Rôle |
|---|---|
| `{protocol}` | **Obligatoire.** `soap` ou `jsonrpc` (ou un protocole enregistré dans la `ProtocolFactory`). |
| `{key}` | Clé d'API, lue par `ApiKeyListener`. |
| `{version}` | Version de l'API, disponible via `ApiRequest::getApiVersion()`. |
| `{style}` | SOAP uniquement : style du document (`rpc-encoded` par défaut). |
| `{options}` | Options de rendu du WSDL, au format `opt1:-opt2` (`-` pour désactiver une option). |

```php
<?php
// src/Api/Hello/HelloApiProvider.php

namespace App\Api\Hello;

use Bdf\Api\Api;
use Bdf\Api\Application;
use Bdf\Api\Definition\Loader\PhpFileLoader as DefinitionFileLoader;
use Bdf\Api\Firewall\ArrayRepository as IpFirewall;
use Bdf\Api\Keys\FileRepository as KeyRepository;
use Bdf\Api\Listeners\ApiKeyListener;
use Bdf\Api\Listeners\IpRestrictionListener;
use Bdf\Api\Listeners\LoggerListener;
use Bdf\Api\Mapping\Loader\PhpFileLoader as MappingFileLoader;
use Bdf\Api\Mapping\Mapper;
use Bdf\Api\Mapping\Registry;
use Bdf\Api\Providers\ApiProviderInterface;
use Bdf\Api\Server\Listeners\MappingListener;
use Bdf\Soap\SoapProtocol;

final class HelloApiProvider implements ApiProviderInterface
{
    public function path(): string
    {
        return '/api/{protocol}/{key}/hello';
    }

    public function configureApi(Api $api, Application $app): void
    {
        $api
            ->setName('hello')
            ->setServiceClass(HelloService::class)
            ->setDefinition((new DefinitionFileLoader(__DIR__.'/definitions.php'))->load())

            // Conversion des paramètres et des retours (facultatif)
            ->addServerListener(new MappingListener(
                new Mapper($app, (new MappingFileLoader(__DIR__.'/mapping.php', new Registry()))->load())
            ))

            // WSDL généré en mémoire, sans second appel HTTP à ?wsdl
            ->setProtocolOptions('soap', [
                SoapProtocol::INTERNAL_WSDL => true,
            ])
            // En-têtes HTTP supplémentaires, quel que soit le protocole
            ->setProtocolOptions('jsonrpc', [
                'headers' => ['X-Api' => 'hello'],
            ])
        ;

        $api->setListeners([
            // Clé d'API obligatoire (erreur 403 si elle est invalide)
            new ApiKeyListener(new KeyRepository($app->getKernel()->getProjectDir().'/config/api/keys.php', 'HelloService')),

            // Restriction par IP (facultatif) : IP exacte, wildcard, CIDR, masque ou plage
            new IpRestrictionListener(new IpFirewall(['127.0.0.1', '10.0.0.0/8', '192.168.1.*'])),

            // Journalisation des requêtes et réponses (facultatif)
            new LoggerListener($app->get('logger')),
        ]);
    }
}
```

> `$app->get()` lit le conteneur Symfony : seuls les services **publics** y sont accessibles. Par exemple, `logger` n'est pas public par défaut. Il faut alors l'exposer via un alias public dans `config/services.yaml`.

#### Déclarer la route côté Symfony (recommandé)

`register()` ajoute la route à la collection du routeur à l'exécution. Mais Symfony compile ses routes en cache. Si ce cache a été généré sans les providers, par exemple par `bin/console cache:warmup` lors d'un déploiement, la route ajoutée à l'exécution est **ignorée** et l'API répond « No route found ».

Pour éviter ce problème, déclarez aussi la route dans le routing Symfony. Le paramètre `_api` doit contenir le nom de classe du provider :

```yaml
# config/routes/api.yaml
api_hello:
    path: /api/{protocol}/{key}/hello
    defaults:
        _api: App\Api\Hello\HelloApiProvider
```

L'appel à `register()` reste nécessaire : c'est lui qui associe le provider à l'API.

### 8. Les clés d'API

Le fichier de clés retourne un tableau `groupe => [clé => propriétaire]`. Le second argument de `FileRepository` sélectionne le groupe :

```php
<?php
// config/api/keys.php

return [
    'HelloService' => [
        'f3b1c2d4e5' => 'Client ACME',
        'a9b8c7d6e5' => 'Partenaire XYZ',
    ],
];
```

Le propriétaire de la clé est accessible dans le service via `$request->getApiKey()->getOwnerName()`. Pour stocker les clés ailleurs (en base de données par exemple), il suffit d'implémenter `Bdf\Api\Keys\RepositoryInterface`.

### 9. Appeler l'API

**JSON-RPC**

```bash
# Carte du service (SMD)
curl https://example.com/api/jsonrpc/f3b1c2d4e5/hello

# Appel
curl -X POST https://example.com/api/jsonrpc/f3b1c2d4e5/hello \
     -H 'Content-Type: application/json' \
     -d '{"jsonrpc":"2.0","id":1,"method":"hello","params":{"name":"World"}}'
# {"result":{"result":"Hello World (from Client ACME)","success":true},"id":"1","jsonrpc":"2.0"}
```

```php
use Bdf\JsonRpc\JsonRpcClient;

$client = new JsonRpcClient('https://example.com/api/jsonrpc/f3b1c2d4e5/hello');
$client->call('hello', ['name' => 'World']); // ['result' => '...', 'success' => true]
```

**SOAP**

```bash
# WSDL
curl 'https://example.com/api/soap/f3b1c2d4e5/hello?wsdl'
```

```php
use Bdf\Soap\SoapClient;

$client = new SoapClient('https://example.com/api/soap/f3b1c2d4e5/hello?wsdl');
$client->call('hello', ['name' => 'World']); // stdClass { result: '...', success: true }
```

## Référence

### Événements

Les listeners déclarés via `Api::setListeners()` sont des `EventSubscriberInterface`. Ils sont ajoutés au dispatcher Symfony uniquement pour les requêtes de l'API concernée.

| Événement (`Bdf\Api\Events\KernelEvents`) | Objet | Moment |
|---|---|---|
| `REQUEST` (`kernel.request`) | `RequestEvent` | Début de la requête, avant la résolution de la route |
| `API` (`kernel.api`) | `ApiEvent` | L'API est résolue |
| `PROTOCOL` (`kernel.protocol`) | `ProtocolEvent` | Le protocole est créé. Une exception levée ici est renvoyée au client sous forme de faute (SoapFault ou erreur JSON-RPC). |
| `RESPONSE`, `EXCEPTION`, `FINISH_REQUEST`, `TERMINATE` | événements HttpKernel | Comme dans Symfony |

Les listeners déclarés via `Api::addServerListener()` interviennent autour de l'appel au service (`Bdf\Api\Server\Events\ServerEvents`) :

- `PRE_SERVICE` : `PreServiceEvent`, permet de modifier les paramètres ;
- `POST_SERVICE` : `PostServiceEvent`, permet de modifier la valeur de retour ;
- `ServiceExceptionEvent` : une exception est levée par le service. `ExceptionBridgeListener`, ajouté automatiquement, la transmet aux listeners `kernel.exception` de Symfony.

### Listeners fournis

| Listener | Rôle |
|---|---|
| `ApiKeyListener` | Lit `{key}` et refuse l'accès (403) si la clé est inconnue |
| `IpRestrictionListener` | Refuse l'accès (403) si l'IP du client n'est pas autorisée |
| `LoggerListener` | Journalise les en-têtes, la requête, la réponse et les erreurs (PSR-3) |
| `BasicHttpAuthListener` | Authentification HTTP Basic (nécessite `b2pweb/bdf-security`) |

### Ajouter un protocole

Un protocole étend `Bdf\Api\Protocol\AbstractProtocol`, puis s'enregistre dans la `ProtocolFactory` :

```php
$container->get(ProtocolFactory::class)->register('xmlrpc', XmlRpcProtocol::class);
```
