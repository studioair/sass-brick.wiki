Миксин для генерации контейнеров. В примере приведен пример генерации контейнеров из bootstrap.

## Пример использования
```
@use 'sass-brick/mixins' as brick;

$breakpoint: (
    576: 540,
    768: 720,
    992: 960,
    1200: 1140,
    1400: 1320,
);

@include brick.initGrid('.container', $breakpoint, 30px);
```