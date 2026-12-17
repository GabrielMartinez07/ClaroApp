# ClaroFin — Landing Cinematográfica Minimalista, Control Completo de TDC con MSI e IA en Deudas

Rediseñaremos la landing page para que respire con claridad visual —fondo animado fluido en azul cobalto y cristal oscuro, galería visual de mockups del producto y cero menciones de Uber Eats—, restringiremos el módulo de Uber Eats exclusivamente a tu cuenta personal, incorporaremos registro y seguimiento integral de compras con tarjetas de crédito (TDC) con meses sin intereses (MSI) y fecha de corte vinculadas automáticamente a tus deudas, e integraremos recomendaciones de IA directamente dentro del módulo de Deudas y TDC.

---

## Decisiones Confirmadas y Alcance

> [!IMPORTANT]
> Las siguientes decisiones fueron confirmadas y guiarán toda la implementación. Al aprobar este plan aplicaremos todos los cambios preservando tu estética Obsidiana, Grafito y Liquid Glass.

- **Landing limpia y sin saturación**: Solo 3 bloques enfocados (Hero con video ambiental fluido, vitrina visual de mockups del producto y bloque final de acceso), eliminando el laboratorio OCR extenso y toda referencia pública a Uber Eats.
- **Estilo del fondo animado**: Video ambiental fluido oscuro en azul cobalto y cristal esmerilado sobre Negro Obsidiana, con pausa automática si el dispositivo prefiere movimiento reducido.
- **Apartado privado de Uber Eats**: Visible y accesible únicamente al iniciar sesión con tu correo personal (`gm4218289@gmail.com`), oculto en la navegación y protegido también a nivel de reglas de base de datos.
- **Control de compras con TDC**: Registro de cargos indicando tarjeta, monto, fecha, categoría y modalidad de pago (contado o MSI de 3 a 24 meses), con fecha de corte, límite de crédito, historial desglosado por tarjeta y actualización automática del saldo de la deuda.
- **Recomendaciones con IA ampliadas**: Además del módulo de Ahorro y el Asesor IA general, añadiremos un panel de recomendaciones estratégicas con Gemini IA directamente dentro de **Deudas y Tarjetas de Crédito**.

---

## 1. Visión General y Propuesta de Valor

- **Qué resuelve**:
  1. **Primera impresión enfocada**: Quien visite ClaroFin entenderá en 5 segundos el propósito de la app —controlar gastos diarios, tarjetas de crédito, deudas y ahorro real en MXN— sin muros de texto ni módulos privados a la vista.
  2. **Trazabilidad total de Tarjetas de Crédito**: Cada compra realizada con TDC queda registrada como gasto en tus movimientos, muestra si está a MSI, se agrupa en el historial propio de esa tarjeta y actualiza automáticamente tu deuda activa sin doble captura.
  3. **Inteligencia accionable donde más cuesta el dinero**: Las recomendaciones de IA en Deudas y TDC analizan tus tasas anuales, porcentaje de utilización de crédito, fechas de corte y pagos comprometidos en MSI para decirte exactamente qué tarjeta pagar primero y cuánto abonar este mes.
- **Público objetivo**: Uso personal diario en México (MXN), manteniendo el flujo profesional y limpio tanto para uso propio (con Uber Eats desbloqueado en tu cuenta) como para cualquier otra persona que pruebe ClaroFin.

---

## 2. Experiencia de Usuario y Diseño Visual

### Flujos Principales de Usuario

1. **Visita a la Landing Page (Pública)**:
   - **Barra superior flotante Liquid Glass (3 zonas)**: Isotipo de doble prisma `ClaroFin` a la izquierda, 3 enlaces limpios (`Producto`, `Tarjetas e IA`, `Acceso`) al centro y botón principal en blanco puro (`Iniciar sesión`) a la derecha.
   - **Hero Cinematográfico**: Fondo fluido animado en azul cobalto y cristal oscuro en movimiento suave + titular corto y contundente en blanco puro + subtítulo de una sola oración + botón principal (`Comenzar con Google`) y vista previa limpia del producto flotando en Liquid Glass.
   - **Vitrina Visual de Mockups (Mini-Reel de Escenas)**: En lugar de formularios y tablas densas, una vitrina visual amplia con imágenes de alta fidelidad de la app en modo Obsidiana (Resumen financiero, Tarjetas TDC y Deudas con IA, Escáner de tickets OCR y Metas de ahorro), con reproducción tipo mini-reel automático (barra de progreso suave, pausa/reproducir y selector limpio de escenas).
   - **Banda Final de Acceso y Pie de Página**: Una sola invitación directa para entrar con Google y un footer silencioso sin menciones de Uber Eats.

2. **Registro y Seguimiento de Compras con TDC**:
   - Desde **Movimientos** o desde el botón rápido **Registrar cargo** dentro de una tarjeta en **Deudas**, el usuario selecciona método de pago `Tarjeta de crédito (TDC)`.
   - Elige la tarjeta registrada (ej. *Nu*, *BBVA Azul*), ingresa el monto, comercio, categoría y elige si es `Contado` o `Meses Sin Intereses (3, 6, 9, 12, 18 o 24 MSI)` visualizando al instante la mensualidad correspondiente.
   - Al guardar, la compra aparece en **Movimientos** (filtrable por TDC), se agrega al historial desplegable de esa tarjeta dentro de **Deudas** y **suma automáticamente al saldo pendiente de esa TDC** (y al eliminar la compra, se revierte el saldo para evitar descuadres).

3. **Plan Inteligente con IA en Deudas y TDC**:
   - Dentro de la vista **Deudas**, un panel dedicado Liquid Glass permite ejecutar **Analizar mis deudas y TDC con IA**.
   - Muestra estrategia recomendada (Avalancha, Bola de Nieve o Equilibrado), tarjeta prioritaria del mes, alertas de utilización de límite o fechas de corte cercanas, peso mensual de tus MSI y acciones concretas ordenadas por ahorro en intereses.

4. **Acceso Privado a Uber Eats**:
   - Si inicias sesión con tu correo personal (`gm4218289@gmail.com`), el apartado **Uber Eats** aparece normalmente en el menú lateral y barra móvil.
   - Para cualquier otro usuario (y en toda la landing pública), el apartado no existe visualmente y su colección permanece bloqueada en base de datos.

### Identidad Visual y Sistema de Diseño

- **Dirección estética**: Minimalismo oscuro arquitectónico (*el complemento del blanco*), manteniendo intacta la identidad Obsidiana y Liquid Glass que aprobaste.
- **Paleta estricta (60-30-10)**:
  - **60% Lienzo**: Negro Obsidiana (`#060911`) y Grafito Profundo (`#0D1320`).
  - **30% Superficies y estructura**: Vidrio líquido translúcido con desenfoque real, bordes finos `1px` en gris titanio (`#1E293B`) y tipografía secundaria en Gris Plata (`#94A3B8` / `#CBD5E1`).
  - **10% Acentos de precisión**: Azul Cobalto y Azul Luz (`#2563EB`, `#3B82F6`, `#60A5FA`) para estados activos, barras de utilización y refracción óptica; Blanco Puro (`#FFFFFF`) reservado para titulares clave, cifras y acción primaria.
  - **Semántica en datos**: Verde esmeralda para saldo saludable/liquidado, ámbar para alertas de utilización (>30% o cerca de corte) y carmesí para sobreutilización o presupuesto excedido —siempre acompañados de texto explícito.
- **Tipografía Sans + Tabular**: `Plus Jakarta Sans` para titulares con `text-wrap: balance`, `DM Sans` para interfaz y `JetBrains Mono` / `tabular-nums` en montos MXN, fechas de corte, tasas y mensualidades MSI.
- **Disciplina Anti-Saturación**: Sin chips ni pills decorativos en metadatos (separadores limpios con `·`), sin puntos pulsantes decorativos, sin tarjetas anidadas dentro de tarjetas y altura fija móvil estrictamente por debajo del 15% de la pantalla.

---

## 3. Decisiones Clave de Producto y Compromisos

- **Fondo animado tipo video en la Landing**:
  - *Enfoque elegido*: Lienzo fluido en tiempo real (`<canvas>` optimizado de ondas líquidas en azul cobalto y cristal oscuro sobre la base óptica Obsidiana) que reproduce un bucle infinito suave a 60fps sin descargas pesadas ni cortes de bucle.
  - *Por qué*: Carga instantáneamente en cualquier dispositivo, nunca falla por bloqueo de codecs o peso de video MP4 y mantiene coherencia cromática exacta con tu paleta Negro/Azul/Blanco.
  - *Alternativas descartadas*: Video MP4 pesado hospedado externamente (riesgo de carga lenta o fallos en red) o generación de video bajo demanda que requiere clave de facturación adicional.

- **Mockups visuales tipo imagen / mini-reel**:
  - *Enfoque elegido*: 4 renders visuales limpios de alta fidelidad generados especialmente para ClaroFin en estética Obsidiana + Liquid Glass (Resumen, Tarjetas TDC e IA, Escáner OCR y Ahorro), exhibidos en un reproductor visual tipo reel con transiciones suaves, barra de tiempo y selector interactivo.
  - *Por qué*: Cumple exactamente con mostrar el funcionamiento de la app mediante visuales limpios en lugar de saturar la landing con widgets interactivos complejos.

- **Sincronización automática TDC → Deudas**:
  - *Enfoque elegido*: Al crear un gasto con método `TDC` ligado a una tarjeta, actualizamos en la misma operación el registro del movimiento y el saldo acumulado (`totalBalance`) de la deuda correspondiente (reactivándola a `activa` si estaba en `$0`), y al eliminar ese cargo descontamos el importe del saldo de la tarjeta.
  - *Por qué*: Evita que el usuario capture dos veces la misma compra y asegura que tanto sus gastos del mes como su deuda real en tarjetas siempre coincidan al centavo.

- **Privacidad en dos capas para Uber Eats**:
  - *Enfoque elegido*: Ocultamiento condicional en la interfaz (navegación, vista y carga de datos) respaldado por verificación de correo electrónico en las reglas de seguridad de Firestore para los registros de jornadas.
  - *Por qué*: Incluso si alguien conociera el nombre de la colección, la base de datos bloqueará cualquier lectura o escritura ajena a tu correo personal.

---

## 4. Arquitectura Técnica y Estrategia de Datos *(Referencia Técnica)*

### Diagrama del Sistema y Flujo de Datos

```
┌────────────────────────────────────────────────────────────────────────────┐
│                           INTERFAZ ANGULAR 21 (SSR)                        │
│                                                                            │
│  ┌────────────────────────────────────┐  ┌──────────────────────────────┐ │
│  │        LANDING MINIMALISTA         │  │    ESPACIO AUTENTICADO       │ │
│  │  • Fondo fluido azul cobalto       │  │  • Resumen / Presupuestos    │ │
│  │  • Vitrina visual tipo mini-reel   │  │  • Movimientos (filtro TDC)  │ │
│  │  • Cero menciones de Uber Eats     │  │  • Deudas & TDC (MSI, corte, │ │
│  └────────────────────────────────────┘  │    historial + Panel IA TDC) │ │
│                                          │  • Ahorro / Escáner / Asesor │ │
│                                          │  • [Privado: Uber Eats solo  │ │
│                                          │     para correo personal]    │ │
│                                          └──────────────┬───────────────┘ │
└─────────────────────────────────────────────────────────┼─────────────────┘
                                                          │
                         ┌────────────────────────────────┴──────────────────┐
                         ▼                                                   ▼
       ┌─────────────────────────────────────┐         ┌──────────────────────────────────┐
       │     ESTADO REACTIVO (SIGNALS)       │         │     SERVIDOR EXPRESS (/api)      │
       │  • AuthStore (valida correo dueño)  │         │  • POST /api/ai/analyze-debts    │
       │  • FinanceStore (TDC ↔ Deudas sync, │────────▶│    (Gemini 4 Hydrogen + JSON     │
       │    cálculo MSI y utilización)       │         │     Schema para plan TDC/Deudas) │
       └─────────────────┬───────────────────┘         │  • POST /api/ai/analyze-finances │
                         │                             │    (enriquecido con contexto TDC)│
                         ▼                             └──────────────────────────────────┘
       ┌─────────────────────────────────────┐
       │        FIREBASE FIRESTORE           │
       │  • transactions (+ método pago,     │
       │    debtId, debtName, MSI)           │
       │  • debts (+ cutoffDay, creditLimit) │
       │  • uberLogs (bloqueado a dueño)     │
       │  • Reglas auditadas y desplegadas   │
       └─────────────────────────────────────┘
```

### Modelo de Datos y Reglas de Seguridad

- **Deudas y Tarjetas de Crédito (`Debt`)**:
  - Se amplía con `cutoffDay` (día de corte mensual `1–31`, opcional para préstamos y activo en TDC) y `creditLimit` (límite de crédito en MXN para calcular utilización real).
  - En las reglas de seguridad, se permite reactivar una TDC (`pagada` → `activa`) cuando recibe un nuevo cargo vinculado, manteniendo validación estricta de dueño, tipos y rangos.
- **Movimientos (`Transaction`)**:
  - Se añaden campos limpios de pago con tarjeta: `paymentMethod` (`efectivo_debito` | `tdc`), `debtId` (ID de la TDC vinculada), `debtName` (nombre visible de la tarjeta), `installmentsTotal` (`1` para contado o `3/6/9/12/18/24` para MSI) y `monthlyInstallment` (cuota mensual calculada).
  - Compatibilidad retroactiva total con movimientos ya guardados previamente (se interpretan como `efectivo_debito` sin requerir migración manual).
- **Registros de Uber Eats (`UberShiftLog`)**:
  - Regla de acceso endurecida con verificación combinada de propietario (`uid`) y correo verificado del titular (`gm4218289@gmail.com`).

### Mapeo de Interacciones Clave

| Flujo Interactivo | Acción del Usuario | Mutación de Estado y Persistencia |
| :--- | :--- | :--- |
| **Mini-Reel de Mockups** | Selecciona escena o pausa/reanuda reproducción | Cambia escena activa con transición fluida sin recargar y reinicia indicador de progreso |
| **Alta de TDC** | Registra deuda tipo *Tarjeta de crédito* con límite y día de corte | Valida rangos, guarda en Firestore y habilita esa tarjeta en los selectores de compra |
| **Cargo con TDC y MSI** | Captura gasto eligiendo tarjeta y meses sin intereses | Calcula cuota mensual, guarda transacción e incrementa automáticamente `totalBalance` de la TDC en Firestore |
| **Historial de gastos por TDC** | Expande una tarjeta en Deudas | Muestra todas las compras vinculadas, total en MSI mensual y botón rápido de nuevo cargo o abono |
| **Recomendación IA en Deudas** | Pulsa *Analizar deudas y TDC con IA* | Envía saldos, tasas, utilización, cortes, MSI y flujo libre a `/api/ai/analyze-debts` y renderiza plan priorizado en MXN |
| **Eliminación de cargo TDC** | Elimina un gasto vinculado a tarjeta | Borra la transacción y descuenta automáticamente ese monto del saldo de la tarjeta vinculada |

> [!NOTE]
> Además de aplicar todas las mejoras anteriores, validaremos las reglas de seguridad de Firestore con ESLint, las desplegaremos en tu base de datos, ejecutaremos pruebas unitarias para la lógica de TDC/MSI/Deudas y verificaremos que la compilación y el servidor de desarrollo arranquen correctamente sin errores.
