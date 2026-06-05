# 🏠 ResumimeBot — Chatbot Inmobiliario para WhatsApp

> **Proyecto privado** — Desarrollado por [Mateo Castillo](https://github.com/cxmateo)

---

## 📌 Descripción

**ResumimeBot** es un chatbot inmobiliario para WhatsApp desarrollado a medida para cubrir una necesidad real de una inmobiliaria chica: la falta de stock propio de propiedades. El bot integra un sistema de scraping automatizado que recopila y mantiene actualizado un catálogo amplio de propiedades de la zona de **Santa Fe, Argentina**, provenientes de múltiples portales inmobiliarios.

El sistema permite a los usuarios buscar propiedades en lenguaje natural argentino, filtrar por zona, tipo, precio y características, explorar resultados en un mapa interactivo, y generar fichas profesionales de propiedades, todo desde WhatsApp.

---

## ✨ Funcionalidades principales

### 🔍 Búsqueda inteligente
- Búsqueda en **lenguaje natural argentino** — "deptos en candioti hasta 120k apta crédito"
- Clasificación de intención mediante **IA (Claude Haiku)**
- Filtros avanzados: barrio/zona, precio, tipo de propiedad, dormitorios, baños, garage, patio, balcón, terraza, antigüedad, metros cuadrados, apta crédito, interno/frente

### 🏘️ Tipos de propiedades disponibles
`casa` · `departamento` · `ph` · `duplex` · `monoambiente` · `terreno` · `local` · `oficina` · `galpón` · `campo` · `quinta` · y más

### 🗺️ Búsqueda por mapa interactivo
- El bot envía un mapa de Santa Fe
- El usuario dibuja el área de interés sobre la imagen y la reenvía
- El sistema detecta el polígono dibujado y filtra propiedades dentro de esa zona

### 📄 Sistema de fichas
- El usuario envía una URL de un portal compatible (Zonaprop, Argenprop, RE/MAX, Mercado Único, Salas, Benuzzi, etc.)
- El bot genera una ficha profesional de la propiedad automáticamente

### 👤 Registro y perfil de usuario
- Flujo de registro guiado paso a paso desde WhatsApp
- Datos editables desde el menú: nombre, inmobiliaria, teléfono, email, dirección, descripción, sitio web, Instagram y logo
- Subida de logo de inmobiliaria como imagen

### 📊 Estadísticas del sistema
- Total de propiedades activas, por tipo, por fuente y por barrio
- Métricas de promedio de dormitorios, baños y metros cuadrados

### 🤖 Backend automatizado
- **Scrapers** que recopilan propiedades de múltiples portales **cada 4 horas**
- **Limpieza automática** de propiedades que ya no aparecen en los portales **cada 5 horas**
- Base de datos PostgreSQL con columnas de referencia geográfica por barrio para búsquedas precisas

---

## 📸 Capturas del bot en acción

<table>
  <tr>
    <td align="center">
      <img src="assets/captura1.jpeg" width="220"/>
    </td>
    <td align="center">
      <img src="assets/captura2.jpeg" width="220"/>
    </td>
    <td align="center">
      <img src="assets/captura3.jpeg" width="220"/>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="assets/captura4.jpeg" width="220"/>
    </td>
    <td align="center">
      <img src="assets/captura5.jpeg" width="220"/>
    </td>
    <td align="center">
      <img src="assets/captura6.jpeg" width="220"/>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="assets/captura7.jpeg" width="220"/>
    </td>
    <td align="center">
      <img src="assets/captura8.jpeg" width="220"/>
    </td>
    <td align="center">
      <img src="assets/captura9.jpeg" width="220"/>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="assets/captura10.jpeg" width="220"/>
    </td>
    <td align="center">
      <img src="assets/captura11.jpeg" width="220"/>
    </td>
    <td align="center">
      <img src="assets/captura12.jpeg" width="220"/>
    </td>    
    <td align="center"></td>
  </tr>
</table>

---

## 🗺️ Zonas y barrios cubiertos (Santa Fe Capital)

| Zona | Zona | Zona |
|------|------|------|
| Costanera | Candioti Norte | Candioti Sur |
| Centro / Microcentro | Guadalupe Norte | Guadalupe Sur |
| Guadalupe Este / Oeste | Barrio Norte | Barrio Sur |
| 7 Jefes | Loyola | Boulevard / Plaza España |
| María Selva | Villa Setúbal | Av. Constituyentes |
| Barranquitas | Centenario | Roma |
| República del Oeste | El Pozo | Villa del Parque |
| Alto Verde | — | — |

---

## 🛠️ Stack tecnológico

| Componente | Tecnología |
|---|---|
| Orquestación de flujos | **n8n** |
| Mensajería WhatsApp | **Evolution API** |
| Clasificación de intención | **Claude Haiku (Anthropic)** |
| Filtros de búsqueda / fichas | **Claude Haiku (Anthropic)** |
| Base de datos | **PostgreSQL** |
| Detección de polígonos en mapa | API propia (`resumimepropiedades.com`) |
| Scraping de portales | Scrapers internos (Python) |
| Subida de imágenes (logos) | API propia (`props.resumimepropiedades.com`) |

---

## 🔄 Flujo general del sistema

```
WhatsApp
   │
   ▼
Webhook (n8n)
   │
   ├─► Guardar mensaje + extraer tipo (texto/imagen/video)
   │
   ├─► Verificar usuario registrado
   │     ├─ No registrado → Flujo de registro paso a paso
   │     └─ Registrado → Continuar
   │
   ├─► Verificar sesión (idle / awaiting_confirmation / editando_perfil / editando_valor / editando_logo)
   │
   ├─► Clasificar intención con IA
   │     ├─ search          → Búsqueda normal con filtros SQL
   │     ├─ search_image    → Búsqueda por mapa (detección de polígono)
   │     ├─ mapa_request    → Enviar mapa de Santa Fe
   │     ├─ ficha           → Generar ficha desde URL
   │     ├─ stats           → Estadísticas de la base de datos
   │     ├─ health_check    → Estado del bot
   │     └─ unknown         → Menú de opciones
   │
   └─► Enviar respuesta vía Evolution API
```

---

## 🗂️ Portales compatibles para fichas

- Zonaprop
- Argenprop
- Mercado Único
- RE/MAX
- Salas Inmobiliaria
- Benuzzi
- Christen
- Demichelis Biasoni
- Loquet
- Bottai
- RAES Inversiones
- Migone Inmobiliaria

---

## 📋 Roadmap / To-do

- [x] Búsqueda por lenguaje natural con IA
- [x] Búsqueda por mapa interactivo con detección de polígono
- [x] Generación de fichas profesionales desde URL
- [x] Sistema de registro y edición de perfil
- [x] Subida de logo de inmobiliaria
- [x] Estadísticas del sistema
- [x] Scraping automático cada 4 horas
- [x] Limpieza automática de propiedades caídas cada 5 horas
- [x] Soporte para alquiler y venta
- [x] Overflow inteligente (límite de 200 resultados con opción de refinado)
- [ ] **Tasación de propiedades** — estimación de valor basada en propiedades vendidas y publicadas en la misma zona, con análisis de precio por m² y tendencias del mercado local

---

## 🔒 Privacidad y acceso

Este proyecto es **privado y de uso exclusivo**. El código fuente, los flujos de n8n y la infraestructura no están disponibles públicamente. El sistema fue desarrollado para satisfacer una necesidad real de una pequeña inmobiliaria y opera sobre datos propios recopilados automáticamente de fuentes públicas.

---

## 👨‍💻 Autor

**Mateo Castillo**  
Desarrollo fullstack, automatizaciones e integraciones con IA.

---

<p align="center">
  <sub>ResumimeBot · Santa Fe, Argentina · Proyecto privado · 2024–2025</sub>
</p>
