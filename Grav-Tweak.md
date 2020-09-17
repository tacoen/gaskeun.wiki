### Will Fix the sass Sourcemapping

File: \user\plugins\gantry5\src\classes\Gantry\Component\Stylesheet\ScssCompiler.php

``` php
            $this->compiler->setSourceMapOptions([
                'sourceMapBasepath' => '',
                'sourceRoot'        => '',
            ]);
```