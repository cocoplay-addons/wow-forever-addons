# WoW Forever Addons: Coco Meal & Coco Quest

[![Total downloads](https://img.shields.io/github/downloads/cocoplay-addons/wow-forever-addons/total?label=total%20downloads)](https://github.com/cocoplay-addons/wow-forever-addons/releases)
[![Latest release](https://img.shields.io/github/v/release/cocoplay-addons/wow-forever-addons?label=latest)](https://github.com/cocoplay-addons/wow-forever-addons/releases/latest)

Two free addons for **World of Warcraft: Forever** (1.60.1). Both work in English and Korean and follow your game client's language.

[한국어 설명은 아래에 있어요](#한국어)

## Download

| Addon | What it does | GitHub | CurseForge |
| --- | --- | --- | --- |
| **Coco Meal** | One button to eat, drink and conjure food and water | [CocoMeal.zip](https://github.com/cocoplay-addons/wow-forever-addons/releases/latest/download/CocoMeal.zip) | [Coco Meal](https://www.curseforge.com/wow/addons/coco-meal) |
| **Coco Quest** | Shows which quests lead to a dungeon, and what your quest items are for | [CocoQuest.zip](https://github.com/cocoplay-addons/wow-forever-addons/releases/latest/download/CocoQuest.zip) | [Coco Quest](https://www.curseforge.com/wow/addons/coco-quest) |

## Coco Meal

Keeps one macro up to date with the food and water in your bags, so you never have to remake it when you level up.

- Eats and drinks the best food and water you have, with one button.
- Mages: conjures water and food when you run low. You choose when to start and how many to make.
- Pressing the button quickly does not conjure extra (out of combat).
- Eats buff food when Well Fed is missing or about to end. You can pick which food to use, or turn this off.
- Hold Alt or right-click the button to drink water only.
- Other classes can use it too, with store-bought food and water.

Settings: `ESC > Options > AddOns > Coco Meal`, or type `/cocomeal config`.

## Coco Quest

Adds a small tag to quests in NPC quest lists and in the quest window.

| Tag | Meaning |
| --- | --- |
| `[Blackrock Depths 1/8]` | Step 1 of 8 in a quest line that leads to a Blackrock Depths quest |
| `[Blackrock Depths]` | A dungeon quest with no quest line before it |
| `[Quest line 2/4]` | Part of a quest chain |

Hover a quest to see the whole quest line, with minimum and recommended levels. It works without any other addon.

Hover an item in your bags to see what it is for:

- Which quests use it, how many you need, and who gives and takes the quest.
- Where to use keys and tools.
- Quest items you are done with say "Used up", and books for the library say "Library book".

Settings: `ESC > Options > AddOns > Coco Quest`, or type `/cocoquest config`.

Some step counts may be wrong. If you find a mistake, please [open an issue](https://github.com/cocoplay-addons/wow-forever-addons/issues).

## Install

1. Unzip the files. You will get a `cocomeal` folder and a `coco_quest` folder.
2. Put them in `World of Warcraft\_forever_\Interface\AddOns`.
3. Close the game completely, start it again, and check that the addons are enabled in the addon list.

---

## 한국어

와우 포에버에서 쓰는 애드온 두 개예요. 직접 쓰려고 만들었고, 계속 다듬고 있어요.

- [코코 밀 (CocoMeal.zip)](https://github.com/cocoplay-addons/wow-forever-addons/releases/latest/download/CocoMeal.zip): 버튼 하나로 물빵을 만들고 먹고 마셔요.
- [코코 퀘스트 (CocoQuest.zip)](https://github.com/cocoplay-addons/wow-forever-addons/releases/latest/download/CocoQuest.zip): 던전으로 이어지는 퀘스트와 단계, 레벨을 미리 알려 줘요. 가방의 아이템에 마우스를 올리면 어디에 쓰는지, 다 쓴 아이템인지, 도서관 책인지도 나와요.

### 설치하는 법

1. 받은 파일의 압축을 풀면 `cocomeal`, `coco_quest` 폴더가 나와요.
2. 두 폴더를 `World of Warcraft\_forever_\Interface\AddOns` 안에 넣어 주세요.
3. 게임을 완전히 껐다가 다시 켜고, 애드온 목록에서 켜져 있는지 확인해 주세요.

퀘스트 단계 수는 다른 퀘스트 애드온의 자료를 가져온 거라 전체 개수가 틀릴 수도 있어요.

## License and credits

- Coco Meal: MIT.
- Coco Quest: GPLv3. Quest-line data comes from NeedRoll (GPLv3) and QuestieDB (GPLv3). See `LICENSE` and `README.txt` inside the zip for details.

These are fan-made addons and are not affiliated with or endorsed by Blizzard Entertainment.
