# Installation Guide

[English](#english) • [Português](#português)

---

# English

## Overview

**Pilgrim - App Studio** is designed to run smoothly out of the box (with live Sandbox API sync or standalone in-memory fallback) without requiring private production keys.

The demo version uses fake/in-memory repositories, allowing the buyer to open the project and run the main e-commerce frontend flow immediately.

## Requirements

Before opening the project, make sure you have:

- Android Studio installed
- Android SDK installed
- A compatible JDK
- Internet access for the first Gradle synchronization and remote demo images
- An Android emulator or physical Android device

The project includes the Gradle Wrapper, so a separate Gradle installation is not required.

## Step 1 — Extract the Project

Extract the purchased ZIP file to a local folder.

Example:

```text
C:\Projects\PilgrimAppStudio\
```

Do not open the project directly from inside the ZIP file.

## Step 2 — Open in Android Studio

Open Android Studio and select:

```text
Open
```

Then select the root project folder.

The correct folder contains files such as:

```text
app/
gradle/
build.gradle.kts
settings.gradle.kts
gradlew
gradlew.bat
```

## Step 3 — Gradle Synchronization

Android Studio should automatically start Gradle synchronization.

If it does not, use:

```text
File
→ Sync Project with Gradle Files
```

The first synchronization may take a few minutes while dependencies are downloaded.

## Step 4 — Select a Device

Run the project using:

- Android Emulator
- Physical Android smartphone
- Physical Android tablet

For a physical device, enable Developer Options and USB Debugging.

## Step 5 — Run the Application

Select the `app` configuration and click:

```text
Run
```

No backend configuration is required for the demo version.

## Demo Data

The starter uses fake/in-memory repositories.

This allows you to test the main flow without a server:

```text
Splash
Login
Home
Product catalog
Search
Product details
Favorites
Cart
Checkout
Addresses
Orders
Exchange / Returns
Notifications
Profile
```

Demo data is intended only for testing and presentation.

## Internet Connection

Internet access may be required for:

- Gradle dependencies
- Remote demo product images
- Remote banner images

The application logic itself does not require a backend connection.

## Clean Build

If you experience an unexpected build issue, try:

```text
Build
→ Clean Project
```

Then:

```text
Build
→ Rebuild Project
```

You can also use:

```bash
./gradlew clean
```

On Windows:

```bash
gradlew.bat clean
```

## Before Production Use

Before publishing a real application, configure at least:

```text
Application ID
App name
Logo
Launcher icon
Production signing key
Backend/API
Authentication
Payment integration
Production data
Privacy policy
Store listing
```

See `CUSTOMIZATION.md` for branding and project customization instructions.

## Important — Application ID

The starter uses a demonstration application ID/package.

Before the first Google Play publication, choose your own unique:

```text
applicationId
```

Example:

```text
com.yourcompany.store
```

Choosing and configuring the production `applicationId` is the buyer's responsibility.

## Package / Namespace

Refactoring the Kotlin package or Android namespace is optional.

The buyer may keep the original source package and change only the `applicationId`.

If a complete package refactor is desired, use Android Studio refactoring tools and create a backup or Git commit before making the change.

## Production Services

The starter does not include production configuration for:

- Firebase
- Google Sign-In
- Payment gateways
- Shipping providers
- Analytics
- Crash reporting
- ERP systems
- External APIs

Accounts, credentials, and production service configurations must be created by the buyer.

## Installation Support

Standard support covers problems that can be reproduced in the original purchased project.

Custom environment configuration, backend integration, and third-party service setup are not included in standard support.

---

# Português

## Visão Geral

O **Pilgrim - App Estúdio** foi desenvolvido para funcionar imediatamente (com sincronização ao vivo na API Sandbox Demo ou fallback autônomo em memória) sem exigir chaves privadas de produção.

A versão demonstrativa utiliza repositories fictícios/em memória, permitindo que o comprador abra o projeto e execute imediatamente o fluxo principal do frontend.

## Requisitos

Antes de abrir o projeto, tenha instalado:

- Android Studio
- Android SDK
- JDK compatível
- Conexão com a internet para o primeiro Gradle Sync e imagens remotas
- Emulador Android ou dispositivo físico

O projeto já inclui o Gradle Wrapper, portanto não é necessário instalar o Gradle separadamente.

## Passo 1 — Extraia o Projeto

Extraia o arquivo ZIP adquirido para uma pasta local.

Exemplo:

```text
C:\Projetos\PilgrimAppEstudio\
```

Não abra o projeto diretamente de dentro do arquivo ZIP.

## Passo 2 — Abra no Android Studio

No Android Studio selecione:

```text
Open
```

Escolha a pasta raiz do projeto.

A pasta correta contém arquivos como:

```text
app/
gradle/
build.gradle.kts
settings.gradle.kts
gradlew
gradlew.bat
```

## Passo 3 — Gradle Sync

O Android Studio deverá iniciar automaticamente a sincronização.

Caso isso não aconteça:

```text
File
→ Sync Project with Gradle Files
```

A primeira sincronização pode levar alguns minutos enquanto as dependências são baixadas.

## Passo 4 — Selecione um Dispositivo

Execute o projeto em:

- Emulador Android
- Smartphone Android físico
- Tablet Android físico

Para um dispositivo físico, habilite as Opções do Desenvolvedor e a Depuração USB.

## Passo 5 — Execute o Aplicativo

Selecione a configuração `app` e pressione:

```text
Run
```

Nenhuma configuração de backend é necessária para executar a demonstração.

## Dados Demonstrativos

O starter utiliza repositories fictícios/em memória.

É possível testar o fluxo principal sem servidor:

```text
Splash
Login
Home
Catálogo
Busca
Detalhes do produto
Favoritos
Carrinho
Checkout
Endereços
Pedidos
Trocas e devoluções
Notificações
Perfil
```

Os dados existem somente para demonstração e testes.

## Conexão com a Internet

A internet pode ser necessária para:

- Dependências Gradle
- Imagens remotas dos produtos
- Imagens remotas dos banners

A lógica do aplicativo não depende de um backend na versão demonstrativa.

## Limpeza do Projeto

Em caso de erro inesperado:

```text
Build
→ Clean Project
```

Depois:

```text
Build
→ Rebuild Project
```

Também pode utilizar:

```bash
./gradlew clean
```

No Windows:

```bash
gradlew.bat clean
```

## Antes de Utilizar em Produção

Antes da publicação real, configure pelo menos:

```text
Application ID
Nome do aplicativo
Logo
Launcher icon
Chave de assinatura
Backend/API
Autenticação
Pagamento
Dados reais
Política de privacidade
Página da loja
```

Consulte `CUSTOMIZATION.md` para instruções de branding e customização.

## Importante — Application ID

O starter utiliza um application ID/package demonstrativo.

Antes da primeira publicação na Google Play, escolha um:

```text
applicationId
```

único.

Exemplo:

```text
br.com.suaempresa.loja
```

A definição e configuração do `applicationId` de produção é responsabilidade do comprador.

## Package / Namespace

A refatoração do package Kotlin ou namespace Android é opcional.

O comprador pode manter o package original do código e alterar somente o `applicationId`.

Caso deseje realizar uma refatoração completa, utilize as ferramentas de refatoração do Android Studio e faça um backup ou commit antes da alteração.

## Serviços de Produção

O starter não inclui configurações reais para:

- Firebase
- Google Sign-In
- Gateways de pagamento
- Transportadoras
- Analytics
- Crash reporting
- ERP
- APIs externas

Contas, credenciais e configurações de produção são responsabilidade do comprador.

## Suporte de Instalação

O suporte padrão cobre problemas reproduzíveis no pacote original adquirido.

Configurações personalizadas de ambiente, integração com backend e configuração de serviços externos não fazem parte do suporte padrão.
