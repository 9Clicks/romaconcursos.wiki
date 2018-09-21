## Instalação
**Comece instalando este pacote pelo Composer. Execute o seguinte no terminal:**

composer require "laravelcollective/html":"^5.2.0"

**Em seguida, adicione seu novo provedor à providersmatriz de :config/app.php**

`  'providers' => [

    // ...
    Collective\Html\HtmlServiceProvider::class,
    // ...

  ],`

**Por fim, adicione dois aliases de classe à aliasesmatriz de :config/app.php**

  `'aliases' => [

    // ...
      'Form' => Collective\Html\FormFacade::class,
      'Html' => Collective\Html\HtmlFacade::class,
    // ...

  ],`