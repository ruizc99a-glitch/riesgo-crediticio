# Análisis de riesgo crediticio

## Contexto
Una plataforma de préstamos entre personas quiere reducir los impagos
sin dejar de prestarle a buenos clientes.
Para la empresa es importante reducir los impagos, porque así protegen su dinero, mantienen su rentabilidad y garantizan que puedan seguir prestando a más personas. sin embargo, tiene que encontrar un equilibrio, no sacrificar demasiadas oportunidades de prestar dinero a buenos clientes, el objetivo es maximizar la rentabilidad sostenible, no simplemente minimizar el porcentaje de rechazos o impagos.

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
Las variables que no usaría para decidir a quién prestar serian, su edad, su lugar de residencia y su género por que usar una de estas variables para negar un prestamos podría ser motivo de discriminación. 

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
