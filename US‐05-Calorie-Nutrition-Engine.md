# US-05: Calorie & Nutritional Data Engine

> 🔵 **Status: Ready** | **Epic:** EPIC-03 Calorie & Nutrition Engine

[[Home]] > [[EPIC-03 Calorie and Nutrition Engine]] > US-05

## User Story
> *As a **User**, I want to see the calories and nutritional values for detected food so I can make informed dietary choices.*

## Details
| Field | Value |
|---|---|
| **Issue ID** | GAIN-005 |
| **GitHub Issue** | [amitabhrepo #5](https://github.com/amitabhg/amitabhrepo/issues/5) |
| **Epic** | [[EPIC-03 Calorie and Nutrition Engine]] |
| **Feature** | Calorie Calculation |
| **Assigned Role** | Developer |
| **Story Points** | 8 SP |
| **Priority** | High |
| **Sprint Week** | Week 1 |
| **Sprint Day** | Day 3-5 (05–07-May-2026) |
| **Status** | 🔵 Ready |

## Description / Tasks
- [ ] Build calorie lookup JavaScript object for all 10 food classes
- [ ] Implement serving size multiplier (default: 1 serving)
- [ ] Display kcal per serving dynamically after AI detection
- [ ] Show Carbohydrates, Protein, Fiber values per serving
- [ ] Implement Health Points scoring system (scale 1-10)
- [ ] Apply colour coding: green = healthy (≥5), red = unhealthy (<5)

## Acceptance Criteria
- [ ] Correct kcal displayed: Idly=58, Masala-Dosa=220, Pizza=285, Jilabi=300, Dhokala=160, Dal-Makhani=181, Samosa=308, Pakode=287, Pani-Puri=170, Fried-Rice=168
- [ ] Carbs, Protein, Fiber values shown for all 10 foods
- [ ] Health points calculated correctly and colour-coded
- [ ] Serving size multiplier updates calorie output instantly

## Nutritional Reference Table
| Food | Kcal | Carbs (g) | Protein (g) | Fiber (g) |
|---|---|---|---|---|
| Idly | 58 | 12.5 | 2.3 | 1.2 |
| Masala-Dosa | 220 | 32.0 | 5.0 | 1.7 |
| Pizza | 285 | 36.0 | 12.0 | 2.3 |
| Jilabi | 300 | 62.4 | 4.2 | 1.0 |
| Dhokala | 160 | 22.0 | 6.0 | 2.0 |
| Dal Makhani | 181 | 20.5 | 6.8 | 3.5 |
| Samosa | 308 | 32.0 | 5.0 | 2.0 |
| Pakode | 287 | 37.7 | 11.3 | 10.7 |
| Pani Puri | 170 | 24.7 | 4.0 | 3.7 |
| Fried Rice | 168 | 21.1 | 6.3 | 0.7 |

## Related Pages
- [[Home]] | Prev: [[US-04 AI Model Integration]] | Next: [[US-06 Food Dropdown and Theme]]