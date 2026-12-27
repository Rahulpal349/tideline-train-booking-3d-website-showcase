# Pseudocode: the general logic of Tideline

The rough order of things, in plain words. It is **simplified** on purpose: the exact methods are
not in here, and this is not the source code.

`→` means "then".

## Contents

1. [From name to sea](#1-from-name-to-sea)
2. [Choosing the train](#2-choosing-the-train)
3. [Choosing a class](#3-choosing-a-class)
4. [Opening a coach](#4-opening-a-coach)
5. [Picking a berth](#5-picking-a-berth)
6. [Going inside](#6-going-inside)
7. [Booking](#7-booking)
8. [On every screen](#8-on-every-screen)

---

## 1. From name to sea

```text
show the name while the site loads
WHEN everything is ready → open the page along the line → show the train
```

---

## 2. Choosing the train

```text
WHEN another train is picked → sky, sea and lamps change to its hour
```

---

## 3. Choosing a class

```text
WHEN a class is picked → go to a coach of that class
show the fare and the berths that are left
```

---

## 4. Opening a coach

```text
close the coach that is open → roll to the new one → open it
show who is asleep and which berths are free
```

---

## 5. Picking a berth

```text
suggest a berth
WHEN another free berth is tapped, in the plan or in the coach → take that one
```

---

## 6. Going inside

```text
WHEN "View from" is tapped → go down to the berth → let the visitor look round
WHEN "Back up" is tapped → return to the open coach
```

---

## 7. Booking

```text
ask for the passengers → show the fare → make the sample ticket
```

---

## 8. On every screen

```text
IF the screen is tall → stand the coach upright and put the plan below it
IF it is wide → lay the coach across and keep the plan as a low strip
```
