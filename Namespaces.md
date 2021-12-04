## Motivation

## Configuration

## Configuration Modes

### Single Path

### Multiple Paths

### Attributes Only

### Paths and Attributes

This is the most explicit configuration.

```yaml
targets:
  $default:
    builders:
      fast_i18n:
        options:
          interfaces:
            MyInterface:
              paths:
                - onboarding.whatsNew.*
              attributes:
                - String title
                - String content
```
