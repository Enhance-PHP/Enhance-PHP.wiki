Enhance PHP has Command Line, HTML and XML reports. 

To get your preferred report, you just pass in the type of report you want:

\Enhance\Core::runTests('Html');

You can use the built-in constants rather than magic strings:

\Enhance\Core::runTests(\Enhance\TemplateType::Html);

The available options are:
```php
    \Enhance\TemplateType::Html
    \Enhance\TemplateType::Xml
    \Enhance\TemplateType::Cli
    \Enhance\TemplateType::Tap
```