Enhance PHP has Command Line, HTML and XML reports. 

To get your preferred report, you just pass in the type of report you want:

```php
\Enhance\Core::runTests('Html');
```

You can use the built-in constants rather than magic strings:

```php
\Enhance\Core::runTests(\Enhance\TemplateType::Html);
```

The available options are:

```php
\Enhance\TemplateType::Cli
\Enhance\TemplateType::Html
\Enhance\TemplateType::Tap
\Enhance\TemplateType::Xml
```