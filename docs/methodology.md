# Methodology / Методология

[Русская версия](#русская-версия)

## CRM vs product model
CRM counts deal rows; an effective deal has stage `Payment Done` and positive months of study. Product analytics counts unique contacts and paying learners. Eight effective deals without contact IDs (€31,850 estimated revenue) are excluded from the customer model. Revenue is estimated from payment terms and months studied, not bank transactions. Missing revenue is not automatically zero.

## Product metrics / Продуктовые метрики
| Metric | Definition / Формула |
|---|---|
| UA | Unique potential contacts / Уникальные потенциальные клиенты |
| B | Unique paying learners / Уникальные оплатившие и начавшие обучение |
| C1 | B / UA |
| AC | Advertising spend / Рекламные расходы |
| CPA | AC / UA |
| CAC | AC / B |
| Revenue | Estimated revenue / Расчётный доход |
| T | Student-months / Студенто-месяцы |
| AOV | Revenue / T |
| APC | T / B |
| CLTV | Revenue / B |
| LTV | Revenue / UA |
| CM | Revenue − AC |

CM excludes other operating and variable costs; it is not net profit. CRM CPA uses paid deals as denominator, unlike product CPA. Product-level scenarios use the same total audience and advertising budget; these costs and CM are not additive across products. Zero-denominator metrics shown as zero in the original product model should not be interpreted as measured zero acquisition costs.

## Scenario and experiment
One driver changes by 1% relative to baseline, not one percentage point. C1, AOV and APC have equal modeled impact; C1 is selected to work with already acquired contacts. The approximate MDE is sqrt(16 × p × (1 − p) / n), with n per arm. At 359 per arm the approximation is particularly unreliable for low expected event counts. No causal effect or actual experiment outcome is claimed.

## Limitations
Monthly correlation (0.95) is descriptive, not causal. Closing-time analysis uses 512 effective deals with valid dates; 322 have missing dates and 3 negative durations. Campaign costs are incompletely matched. Sales staff comparisons do not control for cold/warm leads or assignment quality. The private source data are required for reproduction.

---

## Русская версия

### CRM и продуктовая модель
CRM учитывает строки сделок; эффективная сделка имеет статус `Payment Done` и положительное количество месяцев обучения. Продуктовая аналитика учитывает уникальные контакты и оплативших обучение студентов. Восемь эффективных сделок без ID контакта (расчётный доход €31 850) исключены из клиентской модели. Доход рассчитывается по условиям оплаты и месяцам обучения, а не по банковским транзакциям. Неизвестный доход не приравнивается автоматически к нулю.

### Продуктовые метрики
| Метрика | Определение / формула |
|---|---|
| UA | Уникальные потенциальные клиенты |
| B | Уникальные оплатившие и начавшие обучение |
| C1 | B / UA |
| AC | Рекламные расходы |
| CPA | AC / UA |
| CAC | AC / B |
| Revenue | Расчётный доход |
| T | Студенто-месяцы |
| AOV | Revenue / T |
| APC | T / B |
| CLTV | Revenue / B |
| LTV | Revenue / UA |
| CM | Revenue − AC |

CM не учитывает прочие операционные и переменные расходы и не является чистой прибылью. В CRM знаменателем CPA служит количество оплаченных сделок, в отличие от продуктового CPA. Сценарии по отдельным продуктам используют одну и ту же общую аудиторию и рекламный бюджет; эти расходы и CM нельзя суммировать по продуктам. Нулевые значения метрик при нулевом знаменателе в исходной продуктовой модели не следует интерпретировать как измеренные нулевые затраты на привлечение.

### Сценарный анализ и эксперимент
Один фактор изменяется на 1% относительно базового значения, а не на один процентный пункт. C1, AOV и APC имеют одинаковый расчётный эффект; C1 выбрана для работы с уже привлечёнными контактами. Приближённая формула MDE: sqrt(16 × p × (1 − p) / n), где n — размер одной группы. При 359 участниках на группу приближение особенно ненадёжно при малом ожидаемом числе событий. Причинный эффект или фактический результат эксперимента не заявляются.

### Ограничения исследования
Месячная корреляция (0,95) носит описательный, а не причинный характер. Анализ времени закрытия включает 512 эффективных сделок с корректными датами; у 322 отсутствуют даты, у 3 длительность отрицательная. Рекламные расходы сопоставлены с кампаниями не полностью. Сравнение сотрудников отдела продаж не учитывает различия между холодными и тёплыми лидами и качество распределения заявок. Для воспроизведения необходимы закрытые исходные данные.
