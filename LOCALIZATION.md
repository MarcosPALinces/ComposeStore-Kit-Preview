# Localization Guide

[English](#english) • [Português](#português)

---

# English

## Overview

**Pilgrim - App Studio** is designed to support native Android localization through standard string resources (`EN` & `PT-BR`).

The recommended commercial setup uses:

```text
app/src/main/res/
├── values/
│   └── strings*.xml
└── values-pt-rBR/
    └── strings*.xml
```

The default `values/` resources should contain English, while `values-pt-rBR/` should contain Brazilian Portuguese.

Android automatically selects the appropriate resources according to the device language.

## Recommended Language Structure

Example:

```text
res/
├── values/          → English / default
├── values-pt-rBR/   → Brazilian Portuguese
├── values-es/       → Spanish
├── values-fr/       → French
└── values-de/       → German
```

Additional languages can be added without changing navigation, ViewModels, repositories, or business logic.

## String Resources

Avoid user-facing text written directly inside composables.

Prefer:

```kotlin
Text(
    text = stringResource(
        R.string.product_details_title
    )
)
```

instead of:

```kotlin
Text(
    text = "Product details"
)
```

The same rule applies to:

- Screen titles
- Buttons
- Dialogs
- Snackbars
- Error messages
- Empty states
- `contentDescription`
- Form labels
- Navigation labels
- Confirmation messages

## Example

Default English resource:

```xml
<string name="product_details_title">Product details</string>
<string name="product_details_buy">Buy</string>
<string name="product_details_go_to_cart">Go to cart</string>
```

Brazilian Portuguese:

```xml
<string name="product_details_title">Detalhes do produto</string>
<string name="product_details_buy">Comprar</string>
<string name="product_details_go_to_cart">Ir para o carrinho</string>
```

## Adding a New Language

To add Spanish, create:

```text
app/src/main/res/values-es/
```

Then add translated string resources using the same resource names.

Example:

```xml
<string name="product_details_title">Detalles del producto</string>
<string name="product_details_buy">Comprar</string>
<string name="product_details_go_to_cart">Ir al carrito</string>
```

Do not rename resource keys between languages.

## Formatting Parameters

Use Android placeholders for dynamic values.

Example:

```xml
<string name="cart_items_count">%1$d items</string>
```

Usage:

```kotlin
stringResource(
    R.string.cart_items_count,
    itemCount
)
```

For Brazilian Portuguese:

```xml
<string name="cart_items_count">%1$d itens</string>
```

## Currency and Locale

Translation and currency are separate concerns.

The demo may format values using a demonstration locale. A production application should define:

- Supported currencies
- Locale rules
- Decimal formatting
- Currency symbol behavior
- Backend monetary representation

For real commerce applications, avoid floating-point values for money whenever possible.

## Buyer Responsibility

The starter may include English and Brazilian Portuguese resources.

Additional languages and translation quality for production use are the buyer's responsibility.

Before release, review all user-facing text for:

- Grammar
- Regional terminology
- Currency
- Date formats
- Address formats
- Legal text
- Payment terminology

---

# Português

## Visão Geral

O **Pilgrim - App Estúdio** foi estruturado para utilizar o sistema padrão de internacionalização nativa do Android (`PT-BR` e `EN`) através de recursos de string.

A configuração comercial recomendada utiliza:

```text
app/src/main/res/
├── values/
│   └── strings*.xml
└── values-pt-rBR/
    └── strings*.xml
```

O diretório `values/` deve conter o idioma padrão em inglês e `values-pt-rBR/` deve conter Português do Brasil.

O Android seleciona automaticamente os resources de acordo com o idioma configurado no dispositivo.

## Estrutura Recomendada

Exemplo:

```text
res/
├── values/          → Inglês / padrão
├── values-pt-rBR/   → Português do Brasil
├── values-es/       → Espanhol
├── values-fr/       → Francês
└── values-de/       → Alemão
```

Novos idiomas podem ser adicionados sem modificar navegação, ViewModels, repositories ou regras de negócio.

## Recursos de String

Evite textos visíveis ao usuário escritos diretamente nos composables.

Prefira:

```kotlin
Text(
    text = stringResource(
        R.string.product_details_title
    )
)
```

em vez de:

```kotlin
Text(
    text = "Detalhes do produto"
)
```

A mesma regra vale para:

- Títulos
- Botões
- Diálogos
- Snackbars
- Mensagens de erro
- Estados vazios
- `contentDescription`
- Labels de formulário
- Navegação
- Mensagens de confirmação

## Exemplo

Inglês padrão:

```xml
<string name="product_details_title">Product details</string>
<string name="product_details_buy">Buy</string>
<string name="product_details_go_to_cart">Go to cart</string>
```

Português do Brasil:

```xml
<string name="product_details_title">Detalhes do produto</string>
<string name="product_details_buy">Comprar</string>
<string name="product_details_go_to_cart">Ir para o carrinho</string>
```

## Adicionando um Novo Idioma

Para adicionar espanhol, crie:

```text
app/src/main/res/values-es/
```

Depois adicione as traduções utilizando as mesmas chaves.

Exemplo:

```xml
<string name="product_details_title">Detalles del producto</string>
<string name="product_details_buy">Comprar</string>
<string name="product_details_go_to_cart">Ir al carrito</string>
```

Não altere os nomes das chaves entre idiomas.

## Parâmetros Dinâmicos

Utilize placeholders do Android.

Exemplo:

```xml
<string name="cart_items_count">%1$d itens</string>
```

Uso:

```kotlin
stringResource(
    R.string.cart_items_count,
    itemCount
)
```

## Moeda e Locale

Idioma e moeda são assuntos separados.

Uma aplicação de produção deve definir:

- Moedas suportadas
- Regras de locale
- Formatação decimal
- Símbolos monetários
- Representação monetária no backend

Para aplicações comerciais reais, evite ponto flutuante para valores financeiros sempre que possível.

## Responsabilidade do Comprador

O starter poderá incluir inglês e Português do Brasil.

Idiomas adicionais e a qualidade das traduções utilizadas em produção são responsabilidade do comprador.

Antes da publicação, revise:

- Gramática
- Termos regionais
- Moeda
- Datas
- Formato de endereço
- Textos legais
- Termos de pagamento
