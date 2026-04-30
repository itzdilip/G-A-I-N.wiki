# US-04: Integrate Teachable Machine AI Model for Food Detection

> 🔵 **Status: Ready** | **Epic:** EPIC-02 AI Model & Food Detection Engine

[[Home]] > [[EPIC-02 AI Model and Food Detection]] > US-04

## User Story
> *As a **User**, I want to upload a food image and have GAIN auto-detect the food type using AI so I get instant classification.*

## Details
| Field | Value |
|---|---|
| **Issue ID** | GAIN-004 |
| **GitHub Issue** | [amitabhrepo #4](https://github.com/amitabhg/amitabhrepo/issues/4) |
| **Epic** | [[EPIC-02 AI Model and Food Detection]] |
| **Feature** | AI Image Classification |
| **Assigned Role** | Developer |
| **Story Points** | 8 SP |
| **Priority** | High |
| **Sprint Week** | Week 1 |
| **Sprint Day** | Day 2-4 (04–06-May-2026) |
| **Status** | 🔵 Ready |

## Description / Tasks
- [ ] Load TensorFlow.js library from CDN in index.html
- [ ] Load Teachable Machine model from `my_model/model.json`
- [ ] Implement image upload `<input type="file">` element
- [ ] Run `model.predict()` on uploaded image using TensorFlow.js
- [ ] Display top prediction with confidence percentage
- [ ] Map model output to 10 food classes: Idly, Masala-Dosa, Pizza, Jilabi, Dhokala, Dal-Makhani, Samosa, Pakode, Pani-Puri, Fried-Rice

## Acceptance Criteria
- [ ] AI model loads in browser within 3 seconds
- [ ] Image upload triggers prediction automatically
- [ ] Correct food class displayed with >80% confidence on test images
- [ ] All 10 food classes correctly identified
- [ ] Confidence percentage displayed alongside food name

## Supported Food Classes
| Food | Calories/Serving |
|---|---|
| Idly | 58 kcal |
| Masala-Dosa | 220 kcal |
| Pizza | 285 kcal |
| Jilabi | 300 kcal |
| Dhokala | 160 kcal |
| Dal Makhani | 181 kcal |
| Samosa | 308 kcal |
| Pakode | 287 kcal |
| Pani Puri | 170 kcal |
| Fried Rice | 168 kcal |

## Related Pages
- [[Home]] | Prev: [[US-03 Dev Environment Setup]] | Next: [[US-05 Calorie Nutrition Engine]]