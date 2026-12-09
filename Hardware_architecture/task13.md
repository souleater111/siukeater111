# Вариант 13: решения задач

## Задача 1

**Дано:** $(X > 4) \vee \overline{(X > 1)} \vee (X > 4)$, при $X = 0$.
**Решение:**

- $X > 4 \Rightarrow 0 > 4 \Rightarrow$ ложь;
- $X > 1 \Rightarrow 0 > 1 \Rightarrow$ ложь $\Rightarrow$ истина = ложь;
- $\overline{(X > 1)} \Rightarrow \overline{\text{ложь}} \Rightarrow$ истина;
- ложь $\vee$ истина $\vee$ ложь $=$ ложь $\vee$ истина $=$ истина.

**Ответ:** 1.


---

## Задача 2 (Высказывание)

**Дано:** «Число делится на 6, если оно делится одновременно и на 2, и на 4».
**Решение:**

- По условию фраза «А, если B» записывается в виде импликации: $B \rightarrow A$;
- Высказывание $B$ (Число делится на 2 и на 4) означает, что число кратно 4;
- Высказывание $A$ (Число делится на 6);
- Проверим истинность импликации $B \rightarrow A$ с помощью контрпримера: число 4 делится на 4 (истина), но не делится на 6 (ложь);
- Из истины следует ложь ($1 \rightarrow 0$), следовательно, импликация ложна.

**Ответ:** утверждение ложно.

---

## Задача 3 (Формула)

![asd](2.jpg)

![asd](photo.jpg)
---

## Задача 4

### Задача 4

*  (B ∨ ¬A) ∧ (B ∧ A) ∧ B
* (B ∧ B ∧ A) ∨ (¬A ∧ B ∧ A)
* (B ∧ A) ∨ (A ∧ ¬A ∧ B)
* (B ∧ A) ∨ (0 ∧ B)
* (B ∧ A) ∨ 0
* **B ∧ A**

---

## Задача 5

 \( ((X \land Y) \lor (\overline{Y} \leftrightarrow \overline{X})) \lor \overline{(X \lor Y)} \)

\( \overline{(X \lor Y)} = \overline{X} \land \overline{Y} \)

\( \overline{Y} \leftrightarrow \overline{X} = (\overline{Y} \land \overline{X}) \lor (Y \land X) \)

\( (X \land Y) \lor (X \land Y) \lor (\overline{X} \land \overline{Y}) \lor (\overline{X} \land \overline{Y}) \)

\( (X \land Y) \lor (\overline{X} \land \overline{Y}) \)