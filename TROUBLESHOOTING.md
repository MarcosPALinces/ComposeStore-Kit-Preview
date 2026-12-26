# Troubleshooting Guide

[English](#english) • [Português](#português)

---

# English

## Overview

This guide covers common problems that may occur when opening, building, or customizing **Pilgrim - App Studio**.

Always test the original purchased package before assuming that a problem was caused by the starter.

## 1. Gradle Sync Fails

Try:

```text
File
→ Sync Project with Gradle Files
```

If the error continues:

- Confirm internet access
- Confirm Android SDK installation
- Confirm the selected JDK is compatible
- Use the Gradle Wrapper included with the project
- Avoid changing dependency versions before the first successful build

## 2. Clean and Rebuild

Use:

```text
Build
→ Clean Project
```

then:

```text
Build
→ Rebuild Project
```

Command line:

```bash
./gradlew clean
```

Windows:

```bash
gradlew.bat clean
```

## 3. Wrong JDK

If Gradle reports Java/JDK compatibility errors:

```text
Android Studio
→ Settings
→ Build, Execution, Deployment
→ Build Tools
→ Gradle
```

Select a compatible Gradle JDK.

Prefer the JDK recommended by the Android Studio version used by the project.

## 4. Missing Android SDK

If Android Studio reports a missing SDK or platform:

```text
Tools
→ SDK Manager
```

Install the SDK platform required by the project and synchronize Gradle again.

## 5. `Unresolved reference: R`

Common causes:

- Invalid XML resource
- Duplicate resource name
- Missing string resource
- Incorrect package import
- Resource compilation error

Check the Build output for XML errors first.

Then try:

```text
Sync Project with Gradle Files
Clean Project
Rebuild Project
```

Also verify that imports use the correct project `R`.

## 6. Image Does Not Load

Demo images may use remote URLs.

Check:

- Internet connection
- URL availability
- HTTPS support
- Whether the remote host still serves the image

A broken demonstration URL does not necessarily indicate a UI error.

Replace unavailable demo URLs with your own image source.

## 7. App Opens but Data Resets

The demo uses fake/in-memory repositories.

Data may reset when:

- The application process is restarted
- The app is reinstalled
- The fake repository instance is recreated

This is expected in the demonstration version.

Production persistence must be implemented by the buyer.

## 8. Navigation Returns to an Unexpected Screen

If navigation was customized, check:

- `AppDestination.kt`
- `AppNavigation.kt`
- `popUpTo`
- `inclusive`
- `launchSingleTop`

Always test navigation before and after modifying destinations.

## 9. Content Appears Behind Android Navigation Bar

Custom bottom bars must respect Android system insets.

For custom Compose bars, a common solution is:

```kotlin
Modifier.navigationBarsPadding()
```

Do not add the same inset multiple times.

Material components that already handle system insets may not require additional padding.

## 10. Content Appears Behind Status Bar

Check:

- Edge-to-edge configuration
- Scaffold insets
- Top app bars
- Custom layouts

Avoid manually adding fixed padding values to compensate for different devices.

Prefer Android WindowInsets support.

## 11. Dark Mode Colors Look Incorrect

Verify that UI components use:

```kotlin
MaterialTheme.colorScheme
```

instead of hardcoded:

```kotlin
Color.White
Color.Black
Color(0xFF...)
```

Hardcoded colors may be intentional for some visual assets, but normal UI surfaces and text should follow the theme.

## 12. Strings Are Missing After Localization

Check that each language contains the same resource keys.

Example:

```text
values/strings.xml
values-pt-rBR/strings.xml
```

If a translation is missing, Android falls back to the default resource when available.

Do not use different resource names for each language.

## 13. Errors After Changing `applicationId`

Changing `applicationId` should not require renaming every Kotlin package.

After changing it:

- Sync Gradle
- Clean the project
- Rebuild
- Reinstall the application if necessary

External services may require new configuration for the new application ID.

## 14. Errors After Renaming Package / Namespace

Package refactoring is optional and more invasive.

Before refactoring:

```text
Create a backup
or
Create a Git commit
```

Use Android Studio Refactor tools instead of manual global replacement.

After refactoring, search for the old package name and rebuild the project.

## 15. App Does Not Install on Device

Check:

- Minimum Android version
- Available device storage
- USB debugging
- Existing conflicting application signature
- Application ID conflicts

If necessary, uninstall the previous test build from the device and run again.

## 16. Build Works on One Machine but Not Another

Compare:

- Android Studio version
- JDK
- Android SDK
- Gradle settings
- Local environment files

Do not include machine-specific files such as `local.properties` in the commercial package.

## 17. Still Having Problems?

Before contacting support:

```text
[ ] Test the original unmodified package
[ ] Run Gradle Sync
[ ] Clean/Rebuild
[ ] Check JDK
[ ] Check Android SDK
[ ] Read the full Build error
[ ] Confirm whether the issue started after customization
```

When requesting support, provide:

- Android Studio version
- Operating system
- Error message
- Build output
- Steps to reproduce
- Whether the original package was modified

---

# Português

## Visão Geral

Este guia cobre problemas comuns ao abrir, compilar ou customizar o **Pilgrim - App Estúdio**.

Sempre teste primeiro o pacote original adquirido antes de concluir que o problema está no starter.

## 1. Gradle Sync Falha

Utilize:

```text
File
→ Sync Project with Gradle Files
```

Se continuar:

- Verifique a internet
- Confirme o Android SDK
- Confirme o JDK
- Utilize o Gradle Wrapper do projeto
- Não altere versões de dependências antes do primeiro build bem-sucedido

## 2. Clean e Rebuild

Use:

```text
Build
→ Clean Project
```

depois:

```text
Build
→ Rebuild Project
```

Terminal:

```bash
./gradlew clean
```

Windows:

```bash
gradlew.bat clean
```

## 3. JDK Incorreto

Se houver erro de compatibilidade Java/JDK:

```text
Android Studio
→ Settings
→ Build, Execution, Deployment
→ Build Tools
→ Gradle
```

Selecione um Gradle JDK compatível.

## 4. Android SDK Ausente

Abra:

```text
Tools
→ SDK Manager
```

Instale a plataforma exigida pelo projeto e execute o Gradle Sync novamente.

## 5. `Unresolved reference: R`

Causas comuns:

- XML inválido
- Nome de resource duplicado
- String ausente
- Import incorreto
- Falha na compilação de resources

Primeiro verifique o Build output.

Depois tente:

```text
Sync Project with Gradle Files
Clean Project
Rebuild Project
```

## 6. Imagem Não Carrega

As imagens da demonstração podem utilizar URLs remotas.

Verifique:

- Internet
- Disponibilidade da URL
- HTTPS
- Se o servidor remoto ainda fornece a imagem

Substitua URLs indisponíveis por imagens próprias.

## 7. Dados São Perdidos ao Reiniciar

A demonstração utiliza repositories em memória.

Os dados podem ser reiniciados quando:

- O processo do aplicativo reinicia
- O app é reinstalado
- O repository fake é recriado

Esse comportamento é esperado.

Persistência de produção deve ser implementada pelo comprador.

## 8. Navegação Volta para Tela Inesperada

Verifique:

- `AppDestination.kt`
- `AppNavigation.kt`
- `popUpTo`
- `inclusive`
- `launchSingleTop`

Teste a navegação antes e depois de alterações.

## 9. Conteúdo Atrás da Barra de Navegação Android

Barras inferiores customizadas devem respeitar os insets do sistema.

Uma solução comum é:

```kotlin
Modifier.navigationBarsPadding()
```

Não aplique o mesmo inset várias vezes.

## 10. Conteúdo Atrás da Barra de Status

Verifique:

- Edge-to-edge
- Insets do Scaffold
- TopAppBar
- Layouts customizados

Evite corrigir com paddings fixos específicos para um aparelho.

## 11. Dark Mode com Cores Incorretas

Verifique se a interface utiliza:

```kotlin
MaterialTheme.colorScheme
```

em vez de cores hardcoded.

## 12. Strings Ausentes Após Internacionalização

Confirme que os idiomas utilizam as mesmas chaves.

Exemplo:

```text
values/strings.xml
values-pt-rBR/strings.xml
```

O Android utiliza o idioma padrão como fallback quando disponível.

## 13. Erros Após Alterar `applicationId`

Depois da alteração:

- Gradle Sync
- Clean
- Rebuild
- Reinstale o app, se necessário

Serviços externos podem exigir nova configuração para o novo ID.

## 14. Erros Após Renomear Package / Namespace

A refatoração é opcional e mais invasiva.

Antes:

```text
Faça backup
ou
Crie um commit Git
```

Utilize as ferramentas de Refactor do Android Studio.

Depois, pesquise pelo nome antigo do package e faça rebuild.

## 15. App Não Instala no Dispositivo

Verifique:

- Versão mínima do Android
- Espaço disponível
- Depuração USB
- Assinatura conflitante
- Conflito de application ID

Se necessário, desinstale o build de teste anterior.

## 16. Funciona em Uma Máquina e em Outra Não

Compare:

- Android Studio
- JDK
- Android SDK
- Gradle
- Configuração local

Arquivos como `local.properties` não devem fazer parte do pacote comercial.

## 17. Ainda com Problemas?

Antes de solicitar suporte:

```text
[ ] Testar o pacote original sem modificações
[ ] Executar Gradle Sync
[ ] Clean/Rebuild
[ ] Verificar JDK
[ ] Verificar Android SDK
[ ] Ler o erro completo
[ ] Identificar se começou após customização
```

Ao solicitar suporte, envie:

- Versão do Android Studio
- Sistema operacional
- Mensagem de erro
- Build output
- Passos para reproduzir
- Informação sobre alterações realizadas
