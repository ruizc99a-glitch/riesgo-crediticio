# Análisis de riesgo crediticio

## Contexto
Una plataforma de préstamos entre personas quiere reducir los impagos
sin dejar de prestarle a buenos clientes.
✍️ (2-3 frases: ¿por qué le importa esto al negocio? ¿qué pierde si no lo resuelve?)

## Definiciones
- **Impago:** préstamo con estatus "Charged Off" o "Default".
- **Buen cliente:** préstamo con estatus "Fully Paid".
- Los préstamos vigentes ("Current") se excluyen porque aún no tienen resultado.

## Preguntas de negocio
1. ¿Cómo cambia la tasa de impago según el plazo, el ingreso, el nivel de deuda y el propósito del préstamo?
2. ¿La calificación de riesgo (grade A–G) separa bien a buenos y malos clientes?
3. ¿Qué tienen en común los clientes con buen perfil que aun así cayeron en impago?

## Datos
Lending Club Loan Data (2007–2018), fuente pública en Kaggle.

## Consideraciones éticas
✍️ (1-2 frases: ¿qué variables no usarías para decidir a quién prestar y por qué?)

## Herramientas
SQL (PostgreSQL) · Python (pandas) · Power BI · Git

## Estado
- [x] Etapa 0: alcance y preguntas
- [ ] Etapa 1: SQL
- [ ] Etapa 2: Python
- [ ] Etapa 3: Estadística
- [ ] Etapa 4: Dashboard
- [ ] Etapa 5: Buenas prácticas
- [ ] Etapa 6: Presentación
