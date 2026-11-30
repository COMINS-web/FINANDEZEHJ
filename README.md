# Finanzas EHJ 2026
Sistema de control financiero personal — Ing. Eusebio Hernández

## Cómo se calculan los saldos
Todos los saldos se **reconstruyen a partir de los movimientos**, con la misma regla para cada tipo de cuenta:

| Cuenta | Saldo |
|---|---|
| Caja / débito | `saldoInicial` + ingresos − egresos de esa cuenta |
| Tarjeta / crédito | `saldoBase` + cargos − pagos (los pagos llevan `deudaRef`) |
| Préstamo | `abonadoBase` + abonos ligados (`prestamoRef`) |

Por eso editar o borrar cualquier movimiento deja los saldos cuadrados. Si capturas un saldo a mano (estado de cuenta), se ajusta la base y el histórico se conserva.

**Ingresos y egresos** (Dashboard y Reporte) cuentan solo dinero real que entra o sale de caja/débito. No incluyen traslados entre tus cuentas, préstamos ni cargos a tarjeta (el gasto se cuenta cuando pagas la tarjeta).

## Sincronización
- Los datos viven en el navegador (respaldo local) y en Firestore.
- Abrir la app **no** escribe en la nube; solo las acciones (agregar, editar, borrar).
- Si un dispositivo tenía cambios sin subir y otro guardó mientras tanto, la app pregunta qué versión conservar.
- Seguridad: ver [SEGURIDAD-FIREBASE.md](SEGURIDAD-FIREBASE.md).
