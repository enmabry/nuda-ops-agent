# Agente de Inteligencia Operativa para el sector conservero

Este proyecto automatiza la gestión operativa de una empresa conservera española mediante agentes de IA y herramientas de integración (n8n).

## Estructura del Proyecto

```
├── prompts/          # Personalidades y directrices para Gemini
├── workflows/       # Exportaciones JSON de n8n (respaldo diario)
├── scripts/         # Funciones JavaScript para limpieza de datos PrestaShop
├── .env.example     # Plantilla de variables de entorno
└── README.md        # Este archivo
```

## Componentes

- **Gemini (Google AI)**: Agente director gastronómico para gestión de productos.
- **n8n**: Orquestador de workflows para automatización de procesos.
- **PrestaShop**: Sistema de gestión de tienda online.
- **OpenCode**: Agente CLI para desarrollo y mantenimiento del proyecto.

## Funcionalidades

1. Sincronización de productos entre sistemas.
2. Validación y limpieza de datos.
3. Generación de descripciones y contenido para tienda.
4. Backup automático de workflows de n8n.

## Requisitos

- Node.js 18+
- API Key de Google Gemini
- Instancia de n8n
- PrestaShop con API REST

## Instalación

1. Copiar `.env.example` a `.env` y completar las variables.
2. Ejecutar `npm install` (si hay dependencias).
3. Configurar los workflows en n8n.

## Mantenimiento

- Los workflows se exportan automáticamente cada noche a `/workflows`.
- Revisar regularmente los logs de n8n.
- Actualizar el prompt del director gastronómico según necesidades del negocio.
