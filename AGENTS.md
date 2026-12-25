# AGENTS.md — 360 Los Ríos

Sitio web del grupo: programas, asociaciones gremiales, corporaciones y venta de parcelas.

- **Producción:** www.360losrios.cl. Vercel despliega desde `main`.
- **Stack:** Next.js 16, React 19, Tailwind 4. **Sin base, sin ingreso de usuarios y sin app Android.**

## Reglas de este proyecto

1. **El repositorio es público.** Nada interno, ni nombres de clientes.
2. **Precios y datos de parcelas** se confirman con Eduardo antes de publicarlos.

## Reglas comunes del grupo

- Responder en español, corto y con la fuente. Verificar en el código antes de afirmar.
- **Pedir OK a Eduardo antes de:** fusionar a la rama principal, aplicar una migración, enviar WhatsApp o correos,
  cambiar datos reales o tocar la configuración de producción. Crear una rama y abrir un PR es libre.
- **Nunca:** `supabase db reset`, borrar una base, escribir claves en el repositorio, ni usar `service_role` en el navegador.
- Cada empresa tiene su propia base. No conectar este proyecto a la base de otro.
- La hora es la de Chile. Los servidores corren en UTC.

## Comandos

```bash
npm run dev
npm run lint
npm run build
```

## Dónde está cada cosa

Páginas en `src/app/`: inicio, `ventas`, `asociaciones-gremiales` y `corporaciones-fundaciones`.
