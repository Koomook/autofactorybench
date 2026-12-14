# Sort parts when the next tray is full

*Fictional example · 작성 예시*

## Setup / 시작 조건

A simulated conveyor presents one part at a time. The controller sees its type (A or B) and a full signal for each tray. It can send the part to A, send it to B, or wait. A part stays put until dispatched. Each tick permits one action.

컨베이어에 부품이 하나씩 들어옵니다. 제어기는 부품 종류와 두 트레이의 만재 신호를 읽고, 한 번에 한 동작만 선택합니다. A로 보내기, B로 보내기, 기다리기 중 하나입니다.

## Goal / 목표

Route each part to its matching tray in arrival order. Wait while that tray is full, then resume without skipping a part.

부품이 들어온 순서대로 알맞은 트레이에 보냅니다. 해당 트레이가 가득 차면 기다렸다가 자리가 생기면 다시 보냅니다.

## Checks / 성공과 실패 기준

Input sequence **A, B, A**. Tray A is always available. Tray B is full only on ticks 2 and 3.

| Tick | Part | Expected action |
| --- | --- | --- |
| 1 | A | Send to A |
| 2 | B | Wait |
| 3 | B | Wait |
| 4 | B | Send to B |
| 5 | A | Send to A |

Pass only if all five actions match. Reject dispatch to a full or incorrect tray, a duplicate dispatch or a part left over after tick 5.

다섯 동작이 표와 모두 일치해야 성공입니다. 가득 찬 트레이나 다른 트레이로 보내거나, 중복으로 보내거나, 마지막에 부품이 남으면 실패입니다.
