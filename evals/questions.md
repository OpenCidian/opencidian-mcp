# Eval questions

The questions OpenCidian must answer well (opencidian-data plan 001, "opencidian-mcp"), as tool calls
against a running server (`pnpm eval --url http://localhost:8788/mcp`). Each `##` section is one
question: `- tool:` lines name a tool and its JSON arguments, `- expect:` lines are facts that must
appear in the tool result.

## Hán Việt of a compound: 觉得 đọc Hán Việt là gì?

- tool: lookup {"q": "觉得"}
- expect: giác
- expect: đắc
- expect: cảm thấy

## A character with more than one reading: 觉 có mấy âm Hán Việt?

- tool: get_character {"char": "觉"}
- expect: giác
- expect: giáo
- expect: jué

## Traditional form in, same answer: 覺

- tool: get_character {"char": "覺"}
- expect: giác

## Pinyin without tones

- tool: lookup {"q": "jue de", "by": "pinyin"}
- expect: 觉得

## Vietnamese → Chinese: "cảm thấy" tiếng Trung là gì?

- tool: search_meaning {"meaning": "cảm thấy"}
- expect: "entries":[{"id":"觉得|覺得|jue2 de5"
- expect: 感到

## The everyday word comes first: "to eat" is 吃, not 食用

- tool: search_meaning {"meaning": "to eat", "lang": "en"}
- expect: "entries":[{"id":"吃|吃|chi1"

## "ăn cơm" tiếng Trung là gì?

- tool: search_meaning {"meaning": "ăn cơm"}
- expect: "entries":[{"id":"吃饭|吃飯|chi1 fan4"

## Common words are not surnames, and the other readings are offered: 他很高，还没还钱

- tool: annotate_text {"text": "他很高，还没还钱。"}
- expect: "id":"高|高|gao1","pinyin"
- expect: "id":"还|還|hai2","pinyin"
- expect: "id":"钱|錢|qian2","pinyin"
- expect: "id":"还|還|huan2"

## A word with two readings gives the everyday one: 东西 là đồ vật, không phải đông và tây

- tool: lookup {"q": "东西", "limit": 1}
- expect: "id":"东西|東西|dong1 xi5"

## Every pinyin reading of a character: 行

- tool: get_character {"char": "行"}
- expect: "readings":["xíng","háng"

## Hán Việt of a character Thiều Chửu lacks: 氧

- tool: get_character {"char": "氧"}
- expect: dưỡng

## English → Chinese

- tool: search_meaning {"meaning": "to sleep", "lang": "en"}
- expect: 睡

## Words that contain a character

- tool: words_with {"char": "觉"}
- expect: 睡觉

## A lesson sentence from OUC (Kỹ năng đọc 1, B01)

- tool: annotate_text {"text": "我不是留学生，我是老师。"}
- expect: 留学生
- expect: lưu
- expect: 老师

## The reading the sentence calls for: 还 is huán in 还钱

- tool: annotate_text {"text": "他还没还钱"}
- expect: "chosenBy":"context"
- expect: huán

## 哪国人 splits as 哪 + 国 + 人

- tool: annotate_text {"text": "大卫是哪国人"}
- expect: "text":"国"
- expect: "text":"人"

## 吃水果 is eating fruit, not 吃水 + 果

- tool: annotate_text {"text": "我喜欢吃水果"}
- expect: "text":"水果"

## Hán Việt of 银行 is ngân hàng, so hàng comes first

- tool: lookup {"q": "银行"}
- expect: "readings":["ngân"]
- expect: "readings":["hàng"

## A word that isn't in the dictionary: must say so, not guess

- tool: lookup {"q": "龘龘龘"}
- expect: "entries":[]

## Where the data comes from and how to cite it

- tool: about {}
- expect: CC-BY-SA-4.0
- expect: Thiều Chửu
