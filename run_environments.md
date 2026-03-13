# Como executar o app em diferentes ambientes

## Configuração de Ambientes

O aplicativo agora suporta diferentes ambientes (desenvolvimento e produção) para as URLs das Cloud Functions.

### Ambiente de Desenvolvimento

```bash
# Executa no modo desenvolvimento
flutter run --flavor dev
```

### Ambiente de Produção

```bash
# Executa no modo produção
flutter run --flavor prod
```

## Build para diferentes ambientes

### Android

#### Desenvolvimento

```bash
flutter build apk --flavor dev
```

#### Produção

```bash
flutter build apk --flavor prod
```

### iOS

#### Desenvolvimento

```bash
flutter build ios --flavor dev
```

#### Produção

```bash
flutter build ios --flavor prod
```

## Configuração no VS Code

Para facilitar o desenvolvimento, você pode criar configurações de launch no VS Code:

### .vscode/launch.json

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Flutter Dev",
      "request": "launch",
      "type": "dart",
      "args": ["--flavor dev"]
    },
    {
      "name": "Flutter Prod",
      "request": "launch",
      "type": "dart",
      "args": ["--flavor prod"]
    }
  ]
}
```

## URLs atuais configuradas

- **Desenvolvimento (dev):**

  - Confirm Order: `https://t-get-quotation-pdf-77cmoutiaq-uc.a.run.app/`
  - Get PDF: `https://t-get-quotation-pdf-77cmoutiaq-uc.a.run.app/`

- **Produção (prod):**
  - Confirm Order: `https://p-get-quotation-pdf-77cmoutiaq-uc.a.run.app/` (TODO: atualizar com URL real)
  - Get PDF: `https://p-get-quotation-pdf-77cmoutiaq-uc.a.run.app/` (TODO: atualizar com URL real)

## Verificando o ambiente atual

O aplicativo registra o ambiente atual no console ao iniciar. Você também pode adicionar esta linha no `main.dart` para debug:

```dart
EnvironmentConfig.logEnvironment();
```

## Notas importantes

1. As URLs de produção estão atualmente configuradas com placeholders. Atualize-as em `lib/flavors.dart` quando as URLs reais de produção estiverem disponíveis.

2. O ambiente padrão é `dev` quando nenhum parâmetro é especificado.

3. Para Codemagic ou outras ferramentas de CI/CD, você pode configurar a variável de ambiente durante o build:
   - Para desenvolvimento: `--flavor dev`
   - Para produção: `--flavor prod`
