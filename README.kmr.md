# jev

[English](README.md) · Kurmancî

Go SDK, CLI, servera MCP û skilla ajanan ji bo System One APIya [TypeSafe](https://typesafe.ai) û
modela wê, Jev.

Jev nivîsê nanivîse. Tu rewşekê (nivîs an JSON) û pirsên binavkirî dişînî, û her bersiv bi tîp û bi
îhtîmalên kalibrekirî vedigere: îhtîmala erê ji bo **noul**, vebijêrkeke hilbijartî ji bo **choice**,
cihek li ser rubrîka te ji bo **score**, an qutiyeke sînordar ji bo **box**.

Ne girêdayî TypeSafe e. SDK li gorî
[referansa fermî ya APIyê](https://docs.typesafe.ai/api) hatiye nivîsandin û pêşdanasînên SDKyên
fermî dişopîne (guherbarên jîngehê, polîtîkaya ceribandina ji nû ve).

## Sazkirin

```sh
go install github.com/happyhackingspace/jev/cmd/jev@latest
```

an binaryekê ji [releaseyan](https://github.com/happyhackingspace/jev/releases) dakêşe.

Keya APIyê ya xwe ji [konsola TypeSafe](https://console.typesafe.ai/keys) diyar bike:

```sh
export TYPESAFE_API_KEY=...
```

| Guherbar | Pêşdanasîn |
| --- | --- |
| `TYPESAFE_API_KEY` | pêwîst e |
| `TYPESAFE_DEFAULT_MODEL` | `jev-latest` |
| `TYPESAFE_BASE_URL` | `https://api.typesafe.ai` |

## CLI

Rewş ji `-s`, `-f <file>` an stdin tê. Object û arrayên JSON wekî rewşa birêkûpêk têne şandin,
ji ber vê yekê pirs dikarin bi rêyê nîşanî qadan bidin (`` `ticket.subject` ``); `--raw` li şûna
wê wan wekî stringekê dişîne. `--json` bersiva tevahî ya APIyê çap dike.

```sh
jev noul "Is this message spam?" -s "WIN A FREE CRUISE NOW"
jev choice "Which team should handle this ticket?" -f ticket.json \
  -o billing="Payments, invoices, refunds" -o technical -o other
jev score "How urgent is this message?" -s "The site is down for everyone" \
  -l "Can wait" -l "Needs attention this week" -l "Needs attention today"
jev box "Locate the license plate." --image car.jpg
jev models
```

`noul` îhtîmala erê çap dike. `choice` vebijêrka hilbijartî û baweriya wê çap dike, paşê îhtîmala
her vebijêrkê, ya herî muhtemel pêşî. `score` puanê li ser asta herî jor û baweriya wê çap dike, paşê
îhtîmala her astê. `box` `top bottom left right` wekî kesrên wêneyê çap dike.

`noul --threshold` ji bo erê bi 0, ji bo na bi 1 û di xeletiyan de bi 2 derdikeve, ji ber vê yekê
biryarek dikare skrîptekê kontrol bike:

```sh
git diff | jev noul "Does this diff change authentication logic?" --threshold 0.7 && echo "needs review"
```

`jev ask` daxwazeke tevahî bi şêweya JSON a APIyê dişîne, bi çiqas pirs ji her cureyî ku bixwazî.
Wêneyan bi `--image ref=path` pêve bike û refê li cihê ku wêne lê ye binivîse:

```sh
jev ask --image photo-1=door.jpg <<'EOF'
{"state": "photo-1", "questions": {
  "person": {"type": "noul", "instructions": "Is there a person in the photo?"},
  "where":  {"type": "box",  "instructions": "Locate the person."}}}
EOF
```

## Servera MCP

`jev mcp` du amûran li ser stdio pêşkêş dike:

- `jev_ask`: her tevliheviyeke pirsên bi tîp li ser rewşekê, bi wêneyên vebijarkî (rêyên PNG an
  JPEG ên herêmî; pelên din têne redkirin).
- `jev_models`: model û navên alternatîf ên ku ji hesabê re berdest in.

```sh
claude mcp add jev -- jev mcp
```

Clientên din ên MCPê heman fermanê bi kar tînin: `jev` bi argumana `mcp`.

## Plugina Claude Code

Plugin servera MCP û skillekê ku fêrî ajanan dike kengê û çawa Jev bi kar bînin bi hev re pak dike.
Ew binarya `jev` li ser `PATH` dixwaze.

```sh
claude plugin marketplace add happyhackingspace/jev
claude plugin install jev@happyhackingspace-jev
```

Ji bo bikaranîna skillê bi tenê, [`skills/jev`](skills/jev) li peldanka skillan a ajanê xwe kopî
bike. Ji bo sêwirandina kûr a entegrasyonên TypeSafe, [skilla `typesafe-ai`](https://github.com/typesafe-ai/skills)
ya fermî ya TypeSafe vê temam dike.

## Go SDK

```sh
go get github.com/happyhackingspace/jev
```

```go
client, err := jev.New() // reads TYPESAFE_API_KEY
if err != nil {
	return err
}
resp, err := client.SystemOne(ctx, jev.Request{
	State: map[string]any{"message": "I was charged twice. Please refund the extra charge."},
	Questions: jev.Questions{
		"billing": jev.Noul{Instructions: "Is `message` about billing?"},
		"tone": jev.Choice{
			Instructions: "What is the tone of `message`?",
			Criteria:     map[string]any{"angry": "Upset or hostile", "calm": nil},
		},
		"urgency": jev.Score{
			Instructions: "How urgent is `message`?",
			Criteria:     []any{"Can wait", "This week", "Today"},
		},
	},
})
if err != nil {
	return err
}
billing, _ := resp.Noul("billing")    // float64, probability of yes
tone, _ := resp.Choice("tone")        // tone.Choice, *tone.Confidence, tone.Probabilities
urgency, _ := resp.Score("urgency")   // *urgency.Score, urgency.Legend
```

Wêne dikarin bi referansê biçin her cihê ku stringek dikare biçe:

```go
img, err := jev.ReadImage("door.jpg") // PNG or JPEG only
ref := jev.NewRef()
resp, err := client.SystemOne(ctx, jev.Request{
	State:     ref,
	Images:    map[string]jev.Image{ref: img},
	Questions: jev.Questions{"person": jev.Box{Instructions: "Locate the person."}},
})
```

Wêne wekî beşên multipart têne barkirin, û dema ku daxwazek wêne an pirsên box hebin, headera
`TypeSafe-Danger-Zone-Images` bi xweber tê diyarkirin. `Request.LongContext` headera kontekstê ya
dirêj diyar dike.

Vebijêrk: `WithAPIKey`, `WithModel`, `WithBaseURL`, `WithTimeout`, `WithHTTPClient`, `WithRetry`,
`WithUserAgent`. Bi pêşdanasînê client 408, 429 û 5xx (529 jî tê de) du caran bi exponential
backoffa bi jitter ji nû ve diceribîne, û rêzê li `Retry-After-Ms` û `Retry-After` digire. Xeletiyên
APIyê `*jev.APIError` in.

## Lîsans

[MIT](LICENSE)
