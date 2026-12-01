# Norbix — prototipo de prueba

Sistema de gestión para la financiera. Versión de prueba: los datos se guardan en el navegador (localStorage, clave `norbix-v1`).

## Abrir en VS Code

1. Abrir la carpeta `norbix` en VS Code.
2. Instalar la extensión **Live Server** (Ritwick Dey).
3. Clic derecho en `index.html` → **Open with Live Server**.

**Importante:** abrir siempre desde la misma dirección. `127.0.0.1:5500`, `localhost:5500`, otro puerto o el archivo directo (`file://`) tienen cada uno sus propios datos. Si aparece el aviso amarillo de "Datos de ejemplo" y esperabas ver tus datos, estás en otra dirección. Descargá un respaldo con frecuencia (Guardar respaldo).

## Archivos

- `index.html` — toda la app: la plantilla (HTML con estilos inline) y la lógica (clase `Component` dentro del `<script data-dc-script>`).
- `support.js` — el runtime que renderiza la plantilla. No hace falta tocarlo. Necesita internet (carga React desde unpkg).

## Dónde está cada cosa en la lógica

- `seed()` — datos de ejemplo (marcados con `demo: true`).
- `gan()` — ganancia por operación. Cambio: la compra no genera ganancia (solo la comisión, si se cobró); la venta gana precio menos costo promedio (`costos()`), más la comisión. La caja inicial se valúa a la cotización de compra de la primera operación de cada moneda. Préstamos: el interés se reconoce al cobrar, en proporción a lo pagado.
- `eff()` — efecto de cada operación en la caja por moneda (incluye la comisión vía `netoArs()`). Los pesos van a `ARS` (efectivo) o `ARST` (transferencia / banco) según `medio`.
- `ccEff()` — efecto en la cuenta corriente del cliente (positivo = el cliente debe).
- `derive()` — caja, saldos, préstamos pagados y cheques en cartera, calculados desde las operaciones activas.
- `autoImput()` — reparte un pago entre los préstamos abiertos del cliente (el que vence primero va primero).
- `build()` — validación y armado de una operación nueva desde el formulario, más avisos (caja negativa, precio fuera de ±5%).
- `anular()` — marca la operación como anulada (no la borra).
- `movRows` (en `renderVals`) — historial de una moneda: saldo inicial, cada movimiento de `eff()` y saldo acumulado.
- `componentDidUpdate()` — guarda en localStorage solo si cambiaron los datos; avisa si falla. Acá se reemplaza por la llamada a la base de datos.

## Modelo de datos (para la futura base)

- **clients**: `id, name, archivado`. Un cliente con operaciones no se borra: se archiva. Solo se elimina si no tiene ninguna, ni anulada.
- **txs** (operaciones): `id, ts, tipo, clienteId, moneda, monto, precio, ars, refC, refV, cc, com, cuenta, tasa, dias, desc, meses, total, gan, vence, vto, imput[{loanId, monto}], chequeId, sub, nota, anulada{ts, motivo}`
  - `tipo`: `compra | venta | cheque | prestamo | cobranza | pago | pagoent | chequecobro | chequerech | caja`
  - `costoInicial` (por moneda extranjera): lo que costó el saldo inicial; se carga en "Empezar de cero" y es el punto de partida del costo promedio. Las operaciones editadas o anuladas no se muestran en las listas, pero siguen guardadas y salen en el CSV.
  - Vendedores (`vendedores`, por defecto Bernardo y Valentin): una compra o venta puede llevar `vend`. La comisión es un monto en pesos que el usuario carga en cada compra o venta, en cualquier moneda; es obligatorio si hay vendedor. Las operaciones viejas pueden tener `comPts` (puntos) o `comPct` (%): son solo informativos y se respeta su `comV`. `comV` es la comisión en pesos y se descuenta de la ganancia de esa operación. El pago al vendedor es un movimiento de caja `sub: comision` con `vend`, y no vuelve a restar ganancia.
  - Cheques (`cheque`, `chequecobro`, `chequerech`) y `cobranza` están apagados por ahora: no se ofrecen en pantalla, no hay datos de ejemplo y `sinOcultos()` los borra al abrir o cargar un respaldo. El cálculo sigue en el código; para volver a activar uno hay que agregarlo a `TIPOS` y sacarlo de `OCULTOS` (los cheques, además, necesitan de vuelta la sección "Cheques en cartera" en Caja).
  - `sub` (solo `caja`): `gasto | retiro | aporte | ajmas | ajmenos | comision | deposito | extraccion`. `deposito` pasa pesos de efectivo a banco y `extraccion` al revés; no son gasto ni ingreso.
  - `medio`: `transferencia` si los pesos de la operación se cobraron o pagaron por transferencia; si no está, es efectivo (así los datos viejos quedan todos en efectivo). Solo aplica a la parte en pesos.
  - `medio: 'mixto'` + `trf`: pago combinado (compra, venta, pago, pago entregado y préstamo). `trf` son los pesos que fueron por transferencia (caja `ARST`); el resto va a efectivo (`ARS`). El reparto se hace al final de `eff()`.
  - Préstamo con plazo en días: guarda `dias` y `meses = dias / 30`; la `tasa` es diaria (total = capital × (1 + tasa/100 × dias)) y vence a los `dias` días. Sin `dias`, el plazo es en meses (mínimo 1).
  - Plazos fijos (sección propia, tecla 8): `plazofijo` saca el capital de la caja; guarda `tasa` (TNA %), `meses`, `total = monto × (1 + tasa/100 × meses/12)`, `gan`, `vence` y en `nota` dónde está. `pfacred` lo acredita: vuelve `total` a la caja elegida (`pfId` apunta al plazo fijo) y su `gan` es el interés, que se reconoce ese día. Renovar guarda una `pfacred` con `reinv` (lo que se vuelve a poner) y un `plazofijo` nuevo con `renueva` = id del anterior. La plata no pasa por la caja: el plazo fijo renovado no mueve caja y la acreditación solo mueve la diferencia `monto − reinv` (positiva = se retira, negativa = se agrega). Un plazo fijo renovado no se edita: se anula y se vuelve a renovar. Plazo fijo, acreditación y renovación aceptan una fecha anterior (`fecha` en el formulario, `fechaOp()`): se guarda al mediodía de ese día y el vencimiento se calcula desde ahí. No se aceptan fechas futuras ni acreditaciones anteriores al plazo fijo. No se anula un plazo fijo acreditado sin anular antes la acreditación, ni una renovación sin anular antes el plazo fijo nuevo.
  - `imput`: a qué préstamos se aplicó un pago. Los respaldos viejos con `loanId` siguen funcionando.
  - `chequeId`: el cheque que se cobra o rechaza.
  - Las operaciones nunca se borran: anular agrega `anulada` y la excluye de todos los cálculos.
  - Editar no modifica la operación: la anterior queda con `anulada{ts, motivo, reemplazadaPor}` (el motivo detalla qué cambió) y se crea una nueva con `reemplazaA`, la misma fecha y la cotización original.
- **rates**: `{ USD|USDT|EUR|BRL: { c, v } }`, `ccDesc`, `rateLog[]`
- **cajaInicial**: saldo inicial por moneda; `ARST` es el saldo inicial de pesos en banco
- **arqueos**: `ts, rows[{ m, dif }], ajustado`
- **demo**: `true` mientras se usan los datos de ejemplo

Préstamos, saldos de clientes, cheques en cartera y caja se calculan a partir de las operaciones activas; no se guardan aparte.
