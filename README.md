<div align="center">

<img src="assets/images/pilgrim-studio.svg" alt="Pilgrim Official Icon" width="76" />

# Pilgrim — App Estúdio `(PT-BR)` • Pilgrim — App Studio `(EN)`
### **Native Android E-Commerce App • Kotlin 2.3 • Jetpack Compose M3 • Offline-First**
*Pilgrim — Seu conteúdo em movimento.*

[![Explorar Apresentação Interativa](https://img.shields.io/badge/🚀_ACESSAR_APRESENTAÇÃO_INTERATIVA_(HTML_LIVE)-2AE5AF?style=for-the-badge&logo=googlechrome&logoColor=02140D)](https://marcospalinces.github.io/pilgrim-app-preview/)
[![Baixar APK Demo](https://img.shields.io/badge/📱_BAIXAR_APK_DEMO_(DIRETO)-0D1512?style=for-the-badge&logo=android&logoColor=2AE5AF)](https://raw.githubusercontent.com/MarcosPALinces/pilgrim-app-preview/main/APK-Preview/app-demo-release.apk)
[![Testar Web CMS](https://img.shields.io/badge/💻_WEB_CMS_DEMO_(1--CLIQUE)-111615?style=for-the-badge&logo=cloudflare&logoColor=2AE5AF)](https://pilgrim-cms-demo.marcospalinces.workers.dev)

<sub><b>Nota APK (PT-BR):</b> Download imediato (<code>app-demo-release.apk</code> • ~15 MB). Build pré-Play Store ainda sem assinatura oficial da conta de desenvolvedor Google Play — autorize <i>Fontes desconhecidas</i> / <i>Instalar mesmo assim</i> no Android.<br><b>APK Note (EN):</b> Instant direct download (<code>app-demo-release.apk</code> • ~15 MB). Pre-Play Store preview build awaiting official Google Play developer signing — allow <i>Unknown sources</i> / <i>Install anyway</i> on Android.</sub>

<br /><br />

<img src="assets/images/pilgrim-app-live-sync.gif" alt="Pilgrim App Android Nativo + CMS Lado a Lado" width="92%" />

</div>

---

🇧🇷 **PT-BR (`Pilgrim — App Estúdio`):** Cliente móvel Android nativo do ecossistema Headless **Pilgrim**, projetado 100% em **Kotlin 2.3 e Jetpack Compose (Material Design 3)** com arquitetura **Offline-First (Room Database + HTTP ETag)**, segurança **Android Keystore (AES-GCM)** e sincronização Server-Driven UI em tempo real com o CMS Dual-Studio (**App Estúdio** & **Web Estúdio**) e a API **Spring Boot 4 + PostgreSQL 16** (validada por 78 testes integrados).

🇺🇸 **EN (`Pilgrim — App Studio`):** Native Android mobile client of the **Pilgrim** Headless platform, engineered with **100% Kotlin 2.3 and Jetpack Compose (Material Design 3)**, **Offline-First Room persistence (HTTP ETag)**, **Android Keystore (AES-GCM)** session security, and live Server-Driven UI sync with the Dual-Studio Web CMS (**App Studio** & **Web Studio**) and **Spring Boot 4 + PostgreSQL 16** API (backed by 78 integration tests).

### 🌐 Experiência Interativa Completa / Interactive Product Showcase
Explore a arquitetura, o GIF em movimento, capturas reais em alta definição, vídeos a 60fps e o ambiente Sandbox 24/7 diretamente na página interativa:

👉 **[Abrir Apresentação Interativa do Pilgrim — App Estúdio ↗](https://marcospalinces.github.io/pilgrim-app-preview/)**

---

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/images/app-home-real.png" alt="Pilgrim App Android — Home Dinâmica Real" width="76%" />
      <br />
      <sub><b>Home Dinâmica Real (SDUI • Material 3)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/images/app-departamentos-real.png" alt="Pilgrim App Android — Mosaico de Departamentos" width="76%" />
      <br />
      <sub><b>Mosaico de Departamentos Configurável pelo CMS</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/images/Image_6zs5hv6zs5hv6zs5%20(1).jpg" alt="Pilgrim - App Estúdio Home Dinâmica M3" width="100%" />
      <br />
      <sub><b>Vitrine &amp; Catálogo (Temas Claro e Escuro)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/images/Image_6zs5hv6zs5hv6zs5%20(2).jpg" alt="Pilgrim - App Estúdio Campanhas & Cupons" width="100%" />
      <br />
      <sub><b>Campanhas, Cupons &amp; Experiência de Compra</b></sub>
    </td>
  </tr>
</table>

---

### ⚡ Resumo Arquitetural / Core Stack

| Camada / Layer | Tecnologias / Stack |
| :--- | :--- |
| **Android Mobile** | **Kotlin 2.3**, **Jetpack Compose**, **Material Design 3**, **Room (Offline-First)**, UDF + `StateFlow`, Dagger Hilt, Type-Safe Navigation (`kotlinx.serialization`), i18n (`PT-BR` & `EN`). |
| **Segurança, Frete & Checkout** | Android Keystore (`AES-GCM`), HTTPS Strict (`cleartextTrafficPermitted="false"`), cotação Correios (PAC/SEDEX), cupom (`BEMVINDO10`) e Checkout Mercado Pago / Sandbox (PIX & Cartão). |
| **Ecossistema Live 24/7** | [Web CMS Demo (App & Web Estúdio)](https://pilgrim-cms-demo.marcospalinces.workers.dev) • [API Demo `/health`](https://api-demo.135-148-205-131.sslip.io/health) • [Portfólio Marcos Linces](https://marcospalinces.github.io/). |
| **Guias Técnicos (PT/EN)** | [Installation](INSTALLATION.md) • [Localization (i18n)](LOCALIZATION.md) • [Troubleshooting](TROUBLESHOOTING.md) • [Support](SUPPORT.md) • [Third-Party Notices](THIRD_PARTY_NOTICES.md). |

<br>

<div align="center">
  <img src="https://img.shields.io/badge/Kotlin_2.3-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Jetpack_Compose-2AE5AF?style=flat-square&logo=jetpackcompose&logoColor=02140D" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Android_SDK_35-3DDC84?style=flat-square&logo=android&logoColor=02140D" alt="Android SDK 35" />
  <img src="https://img.shields.io/badge/Room_Offline--First-4169E1?style=flat-square&logo=sqlite&logoColor=white" alt="Room" />
  <img src="https://img.shields.io/badge/Spring_Boot_4-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot 4" />
  <img src="https://img.shields.io/badge/78_Testes_API_100%25-10B981?style=flat-square&logo=junit5&logoColor=white" alt="Tests" />
  <img src="https://img.shields.io/badge/Cloudflare_Workers_&_R2-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare" />
</div>
