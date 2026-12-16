# demiurgos

Роли для ИИ-чатов и агентов: что проверять, чего не делать и как честно признавать нехватку данных. / Roles for AI chats and agents. / 面向 AI 聊天与 agent 的角色文件。

[Русский](#ru) · [English](#en) · [中文](#zh)

---

<a id="ru"></a>
## RU — Русский

### Что это

Demiurgos — коллекция ролей для ИИ-чатов и агентов. Роль — это обычный текстовый файл в формате XML: в нём записано, что помощник должен проверить, чего ему нельзя делать и как он признаёт нехватку данных.

Сам по себе файл ничего не включает. Он начинает работать только тогда, когда его загрузит чат, программа или агент. Поэтому «роль есть» и «роль работает» — разные утверждения.

### Кто есть кто

Главный файл — `PROTOS.xml`. Он родитель всех остальных ролей: умеет проектировать новые роли, править старые и выполнять обычные задачи — код, файлы, проверки.

`DEMIURGOS.xml` — символическая ссылка на `PROTOS.xml`. Это старое имя, сохранённое для прежних ссылок; отдельного текста у него больше нет.

Листовые роли:

- `MEFISTOFEL.xml` — посты и статьи для ВКонтакте. Отделяет факт от мнения и не выдаёт догадку за истину.
- `WANGOG.xml` — запросы для генераторов изображений и подписи на постерах.
- `YEU2.xml` — песни и рабочие цепочки ComfyUI для YuE2.
- `PIXAL3D.xml` — трёхмерные модели из фото или текста в ComfyUI.
- `PLAYCANVAS.xml` — браузерные трёхмерные игры на PlayCanvas.
- `BLENDER.xml` — подготовка моделей Blender к выкладке в веб.
- `HTMLFORGE.xml` — мобильные страницы и интерфейсы.
- `PLAYCANVAS-NPC.xml` — поведение неигровых персонажей в PlayCanvas.
- `sfx-stable-diffusion-3-medium.xml` — звук для игр в ComfyUI. Отдельно проверяет, что выбранная модель вообще умеет делать звук.

У каждой роли свой набор номеров правил. Это сделано специально: при разборе видно, откуда взято требование и какая роль за него отвечает.

### Что общего

1. Новая роль появляется только под повторяющуюся нужду. Если хватает правки существующей — правится существующая.
2. Без доказательств нет утверждения. Прочитанный файл доказывает только то, что в нём написано. «Работает» — не доказательство.
3. Статусы честные: `OK`, `ОШИБКА`, `НЕПРИМЕНИМО`, `НЕТ ДАННЫХ`, `БЛОК`. Нехватка данных — это `НЕТ ДАННЫХ`, а не «всё хорошо».

### Как пользоваться

1. Выберите роль под задачу.
2. Вставьте файл целиком первым сообщением или в системную инструкцию чата.
3. Работайте командами роли: `/role`, `/post`, `/song`, `/export`, `/art` и другими.
4. Проверьте результат. Текст роли — предложение, пока среда его не загрузила и вы не увидели, как он работает.

### Версии и изменения

Версия — дата правки в виде `ГГ.ММ.ДД`. Несколько правок за один день получают хвост `.1`, `.2` и дальше. Отдельного файла со списком изменений нет: что и зачем поменялось, записывается в ответе и в сообщении коммита. Старые роли сохраняют прежнюю версию до следующей правки.

Числа потолка и замера живут внутри файлов ролей; в README они не дублируются, чтобы не устаревать.

### Про ссылку

`DEMIURGOS.xml` — символическая ссылка на `PROTOS.xml`. В Linux и macOS она открывается как обычный файл. В Windows при получении копии без поддержки символических ссылок вместо неё может появиться обычный файл `DEMIURGOS.xml` с текстом `PROTOS.xml` внутри — тогда открывайте `PROTOS.xml` напрямую.

Лицензия: Apache 2.0, см. `LICENSE`.

---

<a id="en"></a>
## EN — English

### What it is

Demiurgos is a collection of roles for AI chats and agents. A role is a plain XML text file: it states what the assistant must check, what it must not do, and how it admits missing evidence.

A file activates nothing on its own. It starts working only when a chat, program, or agent loads it. "The role exists" and "the role works" are different claims.

### Who is who

`PROTOS.xml` is the root. It designs and amends roles and also handles ordinary authorized work: code, files, checks.

`DEMIURGOS.xml` is a symbolic link to `PROTOS.xml` — the old name kept for existing links; there is no separate copy.

Leaf roles:

- `MEFISTOFEL.xml` — VK posts and articles. Separates fact from opinion and never turns a guess into a fact.
- `WANGOG.xml` — image-generator prompts and poster captions.
- `YEU2.xml` — songs and ComfyUI YuE2 workflows.
- `PIXAL3D.xml` — 3D models from a photo or text in ComfyUI.
- `PLAYCANVAS.xml` — browser 3D games on PlayCanvas.
- `BLENDER.xml` — preparing Blender assets for the web.
- `HTMLFORGE.xml` — mobile pages and interfaces.
- `PLAYCANVAS-NPC.xml` — non-player character behaviour in PlayCanvas.
- `sfx-stable-diffusion-3-medium.xml` — game sound in ComfyUI, with a check that the chosen model can produce sound at all.

Each role has its own rule numbers, so a review can tell where a requirement came from.

### Shared rules

1. A new role appears only for a recurring need. If amending an existing role is enough, amend it.
2. No evidence, no claim. Reading a file proves only what the file says. "It works" is not evidence.
3. Statuses are honest: `OK`, `ОШИБКА`, `НЕПРИМЕНИМО`, `НЕТ ДАННЫХ`, `БЛОК`. Missing evidence is `НЕТ ДАННЫХ`, never "all good".

### How to use

1. Pick the role for the task.
2. Paste the whole file as the first message or into the chat's system instruction.
3. Work with its commands: `/role`, `/post`, `/song`, `/export`, `/art`, and others.
4. Check the result. Role text is a proposal until the environment loads it and you see how it behaves.

### Versions and changes

The version is the revision date in `YY.MM.DD` form. Several edits on one day get `.1`, `.2`, and so on. There is no separate changelog file: what changed and why goes into the response and the commit message. Older roles keep their previous version until their next revision.

Size ceilings and measurements live inside the role files; README does not repeat them, so they cannot go stale.

### About the link

`DEMIURGOS.xml` is a symbolic link to `PROTOS.xml`. Linux and macOS open it as a normal file. On Windows, a copy checked out without symbolic-link support may contain `DEMIURGOS.xml` as a plain text file with `PROTOS.xml` inside; open `PROTOS.xml` directly then.

License: Apache 2.0, see `LICENSE`.

---

<a id="zh"></a>
## ZH — 中文

### 这是什么

Demiurgos 是一组面向 AI 聊天与 agent 的角色文件。每个角色是一个 XML 文本：其中写明助手必须检查什么、不能做什么，以及缺少证据时如何如实说明。

文件本身不会激活任何能力。只有聊天、程序或 agent 加载它之后，角色才开始工作。「角色存在」和「角色有效」是两回事。

### 角色一览

`PROTOS.xml` 是根角色：负责设计和修订其他角色，也执行普通的授权任务——代码、文件、检查。

`DEMIURGOS.xml` 是指向 `PROTOS.xml` 的符号链接，保留旧名字以兼容旧链接，不再有单独副本。

叶子角色：

- `MEFISTOFEL.xml` — VK 帖子与文章，区分事实与观点。
- `WANGOG.xml` — 图像生成提示词与海报文字。
- `YEU2.xml` — 歌曲与 ComfyUI YuE2 工作流。
- `PIXAL3D.xml` — 在 ComfyUI 中从照片或文字生成三维模型。
- `PLAYCANVAS.xml` — 基于 PlayCanvas 的浏览器三维游戏。
- `BLENDER.xml` — 把 Blender 资产准备到网页可用。
- `HTMLFORGE.xml` — 移动端页面与界面。
- `PLAYCANVAS-NPC.xml` — PlayCanvas 中的非玩家角色行为。
- `sfx-stable-diffusion-3-medium.xml` — ComfyUI 游戏音效，并检查所选模型是否真能生成声音。

每个角色有自己的规则编号，便于追溯要求来自哪里。

### 共同规则

1. 只有出现重复需求才新建角色；修改现有角色够用时就修改。
2. 没有证据就不下结论。读文件只能证明文件里写了什么；「能运行」不是证据。
3. 状态如实：`OK`、`ОШИБКА`、`НЕПРИМЕНИМО`、`НЕТ ДАННЫХ`、`БЛОК`。缺少证据就是 `НЕТ ДАННЫХ`，绝不是「一切正常」。

### 使用方法

1. 按任务选择角色。
2. 把整个文件作为第一条消息或系统指令粘贴。
3. 用角色命令工作：`/role`、`/post`、`/song`、`/export`、`/art` 等。
4. 检查结果。角色文本只是建议，直到环境加载它并实际运行。

### 版本与变更

版本是修订日期，格式为 `YY.MM.DD`；同一天多次修改依次加 `.1`、`.2`。没有单独的变更日志文件：改了什么、为什么改，写在回复和提交说明里。旧角色在下次修订前保留原版本。

体积上限与实测值写在角色文件内部；README 不重复这些数字，以免过期。

### 关于符号链接

`DEMIURGOS.xml` 是指向 `PROTOS.xml` 的符号链接。Linux 和 macOS 会把它当普通文件打开。Windows 在不支持符号链接的检出方式下，`DEMIURGOS.xml` 可能变成内容为 `PROTOS.xml` 的普通文本文件，此时请直接打开 `PROTOS.xml`。

许可证：Apache 2.0，见 `LICENSE`。
