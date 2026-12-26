<div align="center">

  <img src="assets/images/pilgrim-logo.png" alt="Pilgrim Logo" width="84" />

  <h1>Pilgrim — App Estúdio <small>(PT-BR)</small> • Pilgrim — App Studio <small>(EN)</small></h1>
  <p><b>Ecossistema Android E-commerce Offline-First • 100% Jetpack Compose + Material Design 3 + Server-Driven UI</b></p>
  <p><i>Native Android E-Commerce Platform • Kotlin 2.0+ • Room Offline-First • Live Headless CMS &amp; Spring Boot 3 Sandbox</i></p>

  <p>
    <a href="#português-pt-br"><b>🇧🇷 Português (PT-BR)</b></a> &nbsp;•&nbsp;
    <a href="#english-en"><b>🇺🇸 English (EN)</b></a> &nbsp;•&nbsp;
    <a href="https://marcospalinces.github.io/ComposeStore-Kit-Preview/"><b>🌐 Noir Presentation Page</b></a> &nbsp;•&nbsp;
    <a href="https://pilgrim-cms-demo.marcospalinces.workers.dev"><b>💻 Live CMS Demo (1-Click)</b></a>
  </p>

  <img src="https://img.shields.io/badge/Kotlin-2.0%2B-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin 2.0+" />
  <img src="https://img.shields.io/badge/Jetpack_Compose-Material_3-3DDC84?style=flat-square&logo=jetpackcompose&logoColor=051B11" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Room-Offline--First-4169E1?style=flat-square&logo=sqlite&logoColor=white" alt="Room Offline-First" />
  <img src="https://img.shields.io/badge/i18n-PT--BR_%7C_EN-FFFFFF?style=flat-square" alt="PT-BR | EN" />
  <img src="https://img.shields.io/badge/API_Sandbox-24%2F7_Online-10B981?style=flat-square&logo=springboot&logoColor=051B11" alt="Live API" />

</div>

---

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/images/Image_6zs5hv6zs5hv6zs5%20(1).jpg" alt="Pilgrim - App Estúdio Home Dinâmica M3" width="100%" />
      <br />
      <sub><b>Home Dinâmica, Banners &amp; Catálogo (Dark M3) • Dynamic Home &amp; Catalog</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/images/Image_6zs5hv6zs5hv6zs5%20(2).jpg" alt="Pilgrim - App Estúdio Campanhas & Cupons" width="100%" />
      <br />
      <sub><b>Campanhas, Cupons &amp; Experiência de Compra • Campaigns &amp; Shopping UX</b></sub>
    </td>
  </tr>
</table>

---

<h2 id="português-pt-br">🇧🇷 Português (PT-BR) — Pilgrim - App Estúdio</h2>

O **Pilgrim - App Estúdio** (vertical **Pilgrim E-commerce**) é o cliente móvel Android nativo do ecossistema Headless **Pilgrim**, desenvolvido por **Marcos Linces (Linces Dev Estúdio de Aplicações)**. Construído 100% em **Kotlin 2.0+ e Jetpack Compose (Material Design 3)**, opera com arquitetura **Offline-First (Room Database + HTTP ETag)** sincronizada em tempo real com o painel Web CMS e a API Spring Boot 3 + PostgreSQL 16.

### Testar Ecossistema ao Vivo (Sandbox Isolada 24/7)
| Recurso | Link Direto | Descrição |
| :--- | :--- | :--- |
| **1. Baixar APK Demo** | [**Download APK (`APK-Preview/`) ↗**](APK-Preview/app-release.apk) | Aplicativo Android `Pilgrim Demo` (`com.composestore.app.demo`) apontando para o tenant isolado `org-demo`. |
| **2. Abrir Web CMS Demo** | [**Pilgrim — App Estúdio (Login 1-Clique) ↗**](https://pilgrim-cms-demo.marcospalinces.workers.dev) | Altere banners, categorias e produtos pela Galeria Curada e veja refletir no App. |
| **3. Status da API Demo** | [**Healthcheck `/health` (JSON) ↗**](https://api-demo.135-148-205-131.sslip.io/health) | Verificação ao vivo da API Spring Boot 3 + PostgreSQL da Demo. |
| **4. Portfólio Principal** | [**marcospalinces.github.io ↗**](https://marcospalinces.github.io/) | Portfólio completo de engenharia e arquitetura em produção. |

### Destaques Técnicos (PT-BR)
- **100% Jetpack Compose & Material Design 3:** Zero layouts XML; suporte nativo a temas Dark/Light, transições suaves de Splash Screen e componentes adaptativos (`HorizontalPager`, `LazyVerticalGrid`, `AppScaffold`).
- **Offline-First & Sincronização Inteligente:** `Room Database` como fonte única da verdade (Single Source of Truth), cache condicional via `ETag` HTTP e transparência visual entre catálogo remoto do CMS e modo offline.
- **Fluxo E-commerce Ponta a Ponta (18+ Telas):** Splash, Login/Cadastro (com suporte Google Sign-In), Home Server-Driven UI, Departamentos/Subcategorias, Busca, Detalhes do Produto, Favoritos, Carrinho, Cupom (`BEMVINDO10`), Endereços com busca automática de CEP, Checkout Sandbox/PCI-Safe (PIX e Cartão), Histórico de Pedidos, Trocas/Devoluções e Perfil/LGPD.
- **Segurança & Multi-Idioma Nativo:** Sessão protegida via Android Keystore (`AES-GCM`), bloqueio de tráfego HTTP em texto claro (`cleartextTrafficPermitted="false"`), validação mod-11 de CPF/CNPJ e internacionalização nativa (`PT-BR` e `EN`).

---

<h2 id="english-en">🇺🇸 English (EN) — Pilgrim - App Studio</h2>

**Pilgrim - App Studio** (**Pilgrim E-commerce** vertical) is the native Android mobile client of the **Pilgrim** Headless platform, engineered by **Marcos Linces (Linces Dev Applications Studio)**. Built with **100% Kotlin 2.0+ and Jetpack Compose (Material Design 3)**, it runs an **Offline-First architecture (Room Database + HTTP ETag)** synchronized in real time with the Web CMS and a 24/7 Spring Boot 3 + PostgreSQL 16 backend.

### Try the Live Ecosystem (24/7 Isolated Sandbox)
| Resource | Direct Access | Description |
| :--- | :--- | :--- |
| **1. Download Demo APK** | [**Download APK (`APK-Preview/`) ↗**](APK-Preview/app-release.apk) | `Pilgrim Demo` Android build (`com.composestore.app.demo`) targeting the isolated `org-demo` tenant. |
| **2. Open Live Web CMS** | [**Pilgrim — App Studio (1-Click Guest) ↗**](https://pilgrim-cms-demo.marcospalinces.workers.dev) | Reorder storefront sections or swap Curated Gallery images and sync live on the App. |
| **3. Demo API Health** | [**Live `/health` Endpoint (JSON) ↗**](https://api-demo.135-148-205-131.sslip.io/health) | Real-time status of the Spring Boot 3 + PostgreSQL Demo instance. |
| **4. Main Portfolio** | [**marcospalinces.github.io ↗**](https://marcospalinces.github.io/) | Full engineering portfolio and architectural case studies. |

### Engineering Highlights (EN)
- **100% Jetpack Compose & Material 3:** Zero XML views; semantic Dark/Light tokens, fluid Splash Screen continuity, and responsive M3 components.
- **Clean Architecture & Type-Safe UDF:** Unidirectional Data Flow with `StateFlow`, Dagger Hilt DI, and strongly-typed `Navigation Compose` (`kotlinx.serialization`).
- **Offline-First Resilience:** Local `Room Database` Single Source of Truth paired with conditional HTTP `ETag` caching and explicit data-origin indicators.
- **18+ Production-Grade Screens & Security:** Complete shopping lifecycle, CPF/CNPJ & ZIP (CEP) validators, PCI-safe card tokenization + PIX sandbox checkout, Android Keystore (`AES-GCM`) encrypted sessions, and native `EN` / `PT-BR` localization.

---

## 📚 Documentação Técnica / Technical Guides
- [Installation Guide / Guia de Instalação](INSTALLATION.md)
- [Localization Guide / Guia de Internacionalização (PT-BR & EN)](LOCALIZATION.md)
- [Troubleshooting / Solução de Problemas](TROUBLESHOOTING.md)
- [Support Policy / Política de Suporte](SUPPORT.md)
- [Third-Party Notices / Licenças de Terceiros](THIRD_PARTY_NOTICES.md)

---

<div align="center">
  <sub><b>Pilgrim — App Estúdio / App Studio</b> • Engineered by <a href="https://marcospalinces.github.io/">Marcos Linces (Linces Dev)</a></sub>
</div>
