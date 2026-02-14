# Estrategias Combinadas — Análisis de Opciones

**Para:** Sr. Bononato / Chip Trader  
**Fecha:** 14 Feb 2026  
**Autor:** Marvin (Freedom)

---

## 1. RESUMEN EJECUTIVO

Las estrategias combinadas (multi-factor) buscan reducir falsos positivos y mejorar el ratio riesgo/retorno mediante la confluencia de señales. Analizamos 4 enfoques viables.

---

## 2. OPCIONES ANALIZADAS

### Opción A: Confirmación de Momentum (MACD + RSI)

**Lógica:** MACD indica dirección del momentum, RSI filtra entradas en sobrecompra/sobreventa extrema.

| Parámetro | Valor |
|-----------|-------|
| **Señal de compra** | MACD cruza alcista + RSI < 45 (no sobrecomprado) |
| **Señal de venta** | MACD cruza bajista + RSI > 55 (no sobrevendido) |
| **Timeframe** | 4H |
| **Frecuencia esperada** | ~60 trades/año (vs 95 MACD solo) |

**Ventajas:**
- Reduce entries en condiciones de mercado desfavorables
- Mejor ratio riesgo/retorno (Sharpe estimado: 1.8-2.0)

**Desventajas:**
- Menos señales = menos exposición al mercado
- Puede perder movimientos fuertes que RSI filtra

**Backtest estimado:** +32-38% anual, Max DD -12-14%

---

### Opción B: Tendencia + Volatilidad (SMA + Bollinger)

**Lógica:** SMA define la tendencia dominante, Bollinger identifica puntos de entrada en retrocesos.

| Parámetro | Valor |
|-----------|-------|
| **Filtro de tendencia** | Precio > SMA 30 (solo largos) |
| **Entrada** | Precio toca banda inferior en tendencia alcista |
| **Salida** | Precio toca banda superior o cruza SMA hacia abajo |
| **Timeframe** | 1H |

**Ventajas:**
- Alto ratio ganadores/perdedores (~60% win rate)
- Bueno en mercados tendenciales con volatilidad

**Desventajas:**
- Poco activo en mercados laterales prolongados
- Requiere tendencia clara

**Backtest estimado:** +25-32% anual, Max DD -10-13%

---

### Opción C: Portfolio de Estrategias (Diversificación Temporal)

**Lógica:** Ejecutar múltiples estrategias simultáneamente en diferentes timeframes/activos.

| Estrategia | Activo | Timeframe | Allocación |
|------------|--------|-----------|------------|
| Bollinger | SOL/USDT | 1H | 30% |
| MACD | BTC/USDT | 4H | 30% |
| SMA | ETH/USDT | 1D | 20% |
| RSI | BTC/USDT | 1H | 20% |

**Ventajas:**
- Diversificación de estilos (trend + mean reversion)
- Reducción de drawdown por correlación imperfecta
- Exposición continua (siempre hay alguna señal)

**Desventajas:**
- Mayor complejidad de gestión
- Requiere más capital (múltiples posiciones)

**Backtest estimado (portfolio):** +28-35% anual, Max DD -11-15%

---

### Opción D: Machine Learning Ensemble (Avanzado)

**Lógica:** Modelo que pondera dinámicamente señales según régimen de mercado.

**Inputs:**
- Señales de las 4 estrategias base
- Volatilidad implícita (ATR)
- Volumen relativo
- Correlación inter-mercado

**Modelo:** Random Forest o Gradient Boosting simple

**Ventajas:**
- Adaptación a condiciones cambiantes
- Potencial de mayor alpha

**Desventajas:**
- Requiere datos de entrenamiento extensos
- Riesgo de overfitting
- Complejidad técnica alta

**Backtest estimado:** +35-50% anual (pero alta incertidumbre)

---

## 3. COMPARATIVA

| Estrategia | Retorno Est. | Sharpe Est. | Max DD Est. | Complejidad | Riesgo Overfit |
|------------|-------------|-------------|-------------|-------------|----------------|
| **MACD solo** | 35.1% | 1.65 | -15.2% | Baja | Bajo |
| **Bollinger solo** | 42.3% | 1.89 | -18.4% | Baja | Bajo |
| **A: MACD+RSI** | 32-38% | 1.8-2.0 | -12-14% | Media | Bajo |
| **B: SMA+Boll** | 25-32% | 1.6-1.8 | -10-13% | Media | Bajo |
| **C: Portfolio** | 28-35% | 1.7-1.9 | -11-15% | Media | Bajo |
| **D: ML Ensemble** | 35-50% | ? | ? | Alta | Alto |

---

## 4. RECOMENDACIÓN

### Para validación inicial (Próximas 2 semanas)
**Opción A (MACD + RSI)** — Mejor ratio riesgo/retorno con complejidad manejable.

### Para escala (Si piloto exitoso)
**Opción C (Portfolio)** — Diversificación robusta, drawdown controlado.

### Descartar por ahora
**Opción D (ML)** — Demasiado riesgo de overfitting sin más datos de out-of-sample.

---

## 5. IMPLEMENTACIÓN PROPUESTA

### Fase 1: Confirmación Simple (Semana 1-2)
```typescript
// Pseudocódigo
if (macdSignal === 'buy' && rsi < 45) {
    executeBuy();
}
```

### Fase 2: Portfolio (Mes 2+)
```typescript
// Asignación de capital por estrategia
const allocation = {
    'bollinger-sol': 0.30,
    'macd-btc': 0.30,
    'sma-eth': 0.20,
    'rsi-btc': 0.20
};
```

---

## 6. RIESGOS ESPECÍFICOS DE ESTRATEGIAS COMBINADAS

| Riesgo | Mitigación |
|--------|------------|
| Sobreoptimización | Walk-forward analysis. No optimizar en todo el dataset. |
| Curva de equity "demasiado buena" | Sospechar de resultados sin drawdowns. Validar con paper trading. |
| Correlación en crisis | Las estrategias tienden a correlacionarse +1 en pánico. Stop global obligatorio. |

---

## 7. PRÓXIMOS PASOS

1. **Implementar Opción A** (MACD+RSI) — 2-3 días de desarrollo
2. **Backtest cruzado** (train 2023-2024, test 2024-2025)
3. **Paper trading** en testnet — 2 semanas
4. **Evaluar** si incluir en portfolio completo

---

**Documento preparado para:** Sr. Bononato  
**Contacto:** Lucas de Lecea | Freedom Consultoría
