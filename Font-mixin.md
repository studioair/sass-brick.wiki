Миксин для подключения шрифтов через @font-face.

## Пример использования
```
@use 'sass-brick/mixins' as brick;

$fontConfig: (
    weight: (
        200: 'extra-light',
        300: 'light',
        400: 'regular',
        500: 'medium',
        600: 'semi-bold',
        700: 'bold',
    ),
    style: (
        normal: '',
        italic: 'italic',
    ),
);

$oswald: (
    name: 'Oswald',
    weight: (
        200,
        300,
        400,
        500,
        600,
        700,
    ),
    style: (
        normal,
    ),
    format: (
        'variations',
        'woff2',
        'woff',
    ),
    path: '~static/fonts/',
);


@include brick.initFont($fontConfig, $oswald);
```