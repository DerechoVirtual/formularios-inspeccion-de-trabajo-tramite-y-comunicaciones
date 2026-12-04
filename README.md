# Inspección de Trabajo y sanciones administrativas — Escritos de trámite y Comunicaciones y cartas

> Plugin `formularios-inspeccion-de-trabajo-tramite-y-comunicaciones` · **33 formularios** · normativa revisada el 25-11-2026 · requiere Jurisprudenciator

## Para qué sirve

Para tratar con la Inspección de Trabajo y la autoridad laboral: alegaciones a actas de infracción y de liquidación, recursos de alzada contra sanciones en el orden social, pago voluntario con reducción, denuncias ante la Inspección y comunicaciones a la autoridad laboral.

Esta parte reúne: **Escritos de trámite y Comunicaciones y cartas**.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el documento en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del documento (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el documento con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/formularios-inspeccion-de-trabajo-tramite-y-comunicaciones:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de usarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/formularios-inspeccion-de-trabajo-tramite-y-comunicaciones
/plugin install formularios-inspeccion-de-trabajo-tramite-y-comunicaciones@formularios-inspeccion-de-trabajo-tramite-y-comunicaciones
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/formularios-inspeccion-de-trabajo-tramite-y-comunicaciones`.

## Otras partes de esta colección

Los formularios de «Inspección de Trabajo y sanciones administrativas» están repartidos en varios plugins. Instala los que necesites:

- [formularios-inspeccion-de-trabajo](https://github.com/DerechoVirtual/formularios-inspeccion-de-trabajo): Demandas y solicitudes, Contestaciones y oposiciones y Recursos

## Formularios

Este plugin trae 33 formularios. La lista completa, con el código y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/formularios-inspeccion-de-trabajo-tramite-y-comunicaciones:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
