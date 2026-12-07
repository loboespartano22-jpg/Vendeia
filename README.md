# VENDE AI

Aplicación web mobile-first en español. Requiere Node.js 22 o superior.

## Preparar

1. Descomprimir `vende-ai.zip`.
2. Dentro de la carpeta `vende-ai`, ejecutar `npm install`.
3. Copiar `.env.example` a `.env` y configurar `GEMINI_API_KEY` y un `SESSION_SECRET` largo.
4. Para desarrollo: `npm run dev`.
5. Pruebas: `npm test`.
6. Compilación: `npm run build`.
7. Producción local: `npm run build` y luego `npm start`.

La clave de Gemini se usa exclusivamente en el servidor. Sin `GEMINI_API_KEY`, la interfaz carga pero la generación devuelve un error de configuración.

## Pagos

Sin `MERCADOPAGO_ACCESS_TOKEN`, el modo de simulación sólo está habilitado fuera de producción cuando `MP_SANDBOX_SIMULATION=true`. No procesa dinero real. Para cobrar, configurar credenciales de Mercado Pago y `APP_URL` pública. La confirmación se realiza verificando el pago consultado a Mercado Pago, no confiando en el retorno del navegador.

## Antes de producción

El almacenamiento JSON en disco sirve para desarrollo y pruebas en una sola instancia. Para desplegar en plataformas con filesystem efímero o múltiples instancias, migrar `server/store.js` a una base de datos persistente. El límite gratuito está asociado a una cookie de navegador; no equivale a una cuenta verificada y puede reiniciarse si el usuario borra cookies.
