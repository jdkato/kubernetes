# Kubernetes

[Vale](https://vale.sh) styles for the
[Kubernetes documentation style guide](https://kubernetes.io/docs/contribute/style/style-guide/).
The word list, the reader-facing advice, and the formatting standards each
become a rule, and each rule links to the section of the guide it enforces.
Word rules carry the fix: `on-premises` for `on-premise`, `ConfigMap` for
`Config Map`, `API server` for `apiserver`. Formatting rules read the
Markdown source, so they catch what the rendered page hides: a `$ ` prompt
in a shell block, a table with no caption, a link in a heading.

Works on [Markdown](https://docs.vale.sh/formats/markdown), which is what
kubernetes/website is written in.

## Install

Requires Vale 3.21.0 or later. Kubernetes builds on
[Std](https://github.com/vale-cli/Std), the standard library its Latin,
"we", and passive-voice rules extend. Sync pulls Std in, and it stays
present without being enabled.

The Kubernetes docs use Hugo shortcodes, so add the
[Hugo](https://github.com/vale-cli/Hugo) package too. It keeps shortcode
names and arguments out of the prose rules:

```ini
StylesPath = styles
Packages = Hugo, Kubernetes

[*.md]
BasedOnStyles = Kubernetes
```

```console
$ vale sync
```

`Kubernetes` is in the [package library](https://vale.sh/explorer), so the
name is enough. To pin a version, give its release URL instead:
`https://github.com/jdkato/kubernetes/releases/download/<version>/Kubernetes.zip`.

`Kubernetes` is the core style and is always on. `KubernetesStrict` holds
two rules the guide allows exceptions to, and they fire often on existing
pages; turn them on when you want them:

| Style | What it checks |
| ----- | -------------- |
| `Kubernetes` | The word list, API kinds, reader-facing language, code style, headings, links, lists, tables, shortcodes, and code blocks. See below. |
| `KubernetesStrict` | The present tense and the active voice. |

## Rules

| Group | Rule | Examples flagged | Fix |
| ----- | ---- | ---------------- | --- |
| Word list | `Terms` | `on-premise`, `cloud-native`, `open-source`, `Sig-Docs` | `on-premises`, `cloud native`, `open source`, `SIG Docs` |
| | `Capitalization` | `kubernetes`, `docker` in prose | `Kubernetes`, `Docker` |
| | `Spelling` | `behaviour`, `serialise`, `catalogue`, `labelled` | `behavior`, `serialize`, `catalog`, `labeled` |
| API kinds | `APIObjects` | `Config Map`, `configMap`, `the volume object`, `the secret API` | `ConfigMap`, `Volume object`, `Secret API` |
| | `APIKindCode` | `` `PersistentVolume` `` in prose | `PersistentVolume` |
| | `APIServer` | `apiserver`, `APIServers` | `API server`, `API servers` |
| | `Graduation` | `is beta`, `graduated to alpha` | `Beta`, `Alpha` |
| Language | `We` | `we`, `our`, `us`, `let's` | |
| | `Simple` | `just`, `simply`, `easy`, `easily`, `simple` | |
| | `Please` | `Please see the file.` | `See the file.` |
| | `InOrderTo` | `In order to create a ReplicaSet` | `To` |
| | `Latin` | `e.g.`, `i.e.`, `vs.` | `for example`, `that is`, `versus` |
| | `Idioms` | `under the hood`, `turn up a cluster`, `out of the box` | `internally`, `create a cluster`, `by default` |
| | `Dated` | `currently`, `in the current version`, `the new X feature` | |
| | `Future` | `coming soon`, `will be added`, `in a future release` | |
| Code style | `Commands` | `"kubectl apply"` | `` `kubectl apply` `` |
| | `FieldNames` | `the "replicas" field`, bare `kube-system` | `` `replicas` ``, `` `kube-system` `` |
| | `FieldValues` | ``set the value of `x` to "Always"`` or `` to `2` `` | `Always`, `2` |
| | `FilePaths` | `envars.yaml`, `/docs/tutorials` outside code | `` `envars.yaml` `` |
| | `ComponentStart` | `kube-scheduler is the default.` | `The kube-scheduler` |
| | `MeaningfulNames` | `foo`, `baz`, `qux` | |
| | `VersionComments` | `apiVersion: v1 # earlier versions use v1beta1` | |
| | `TrailingSpaces` | spaces at the end of a line | |
| | `Prompt` | `$ kubectl get pods` in a `shell` block | `kubectl get pods` |
| Formatting | `QuotePunctuation` | `called a "fork."` | `called a "fork".` |
| | `UIElements` | `Click "Fork".` | `Click **Fork**.` |
| | `NewTerms` | `A "cluster" is ...` | `A _cluster_ is ...` |
| Headings | `NoH1` | `# Title` in the body | the front matter `title` |
| | `Titles` | `title: Good practices for Kubernetes Secrets` | title case |
| | `Headings` | `## Extend Kubectl With Plugins` | sentence case |
| | `HeadingDepth` | `####` and deeper | |
| | `HeadingLinks` | `## See [the API](/docs/)` | |
| | `BoldHeadings` | a paragraph that is only `**bold text**` | a heading |
| Structure | `ParagraphLength` | a paragraph of six sentences or more | |
| | `LinkText` | `[here](#ports)`, `[link](...)` | |
| | `HTMLLinks` | `<a href=...>`, `{target="_blank"}` | a Markdown link |
| | `ListNumbers` | `2.`, `3.` in an ordered list | `1.` |
| | `TableCaption` | a table outside `{{< table caption="..." >}}` | |
| Shortcodes | `Alerts` | `{{< note >}}`, `{{< caution >}}`, `{{< warning >}}` | `{{< alert ... >}}` |
| | `AlertTitle` | `**Note:**` inside a note | |
| Strict | `PresentTense` | `This command will start a proxy.` | `starts` |
| | `Passive` | `The replica count is specified in the file.` | |

Every rule file starts with a comment that says what it checks, and every
rule links to its section of the guide. `Future`, `NewTerms`,
`FieldValues`, `MeaningfulNames`, `VersionComments`, `TrailingSpaces`,
`HeadingDepth`, `BoldHeadings`, `ParagraphLength`, `ListNumbers`,
`TableCaption`, `Alerts`, and both `KubernetesStrict` rules are
suggestions: the guide gives them as advice with exceptions, or they flag
something that existing pages do often. The other rules are warnings.

`APIObjects` reads a curated list of the core API kinds and the guide's own
examples. A lowercase kind is flagged only when it is named as an object or
an API (`the volume object`), since the guide uses sentence case for
general discussion. `Headings` knows the same kinds, so `## ConfigMaps and
Pods` passes. `Latin` allows `etc.`, as the guide does. `Future` leaves
deprecation notices alone: `will be removed in a future release` passes.
`Capitalization` skips host names and paths such as `docker.io` and
`kubernetes-sigs`. `Terms` skips proper names such as the Cloud Native
Computing Foundation and the `#sig-docs` channel.

## Configuration

Turn on the strict rules, or turn off a rule your pages don't follow yet:

```ini
[*.md]
BasedOnStyles = Kubernetes, KubernetesStrict
Kubernetes.ListNumbers = NO
Kubernetes.Alerts = NO
```

## What it does not check

The content guide's rules about third-party and dual-sourced content are
editorial decisions, not text a rule can read. From the style guide, no
rule checks:

- Code style for the bare names of components. The guide's examples
  disagree with each other: `The kubelet preserves node stability` is a
  don't in one table, and `The kubelet on each node acquires a Lease` is a
  do in another.
- Placeholders in angle brackets, separate blocks for commands and output,
  and diagrams drawn in code blocks.
- Line wrapping, blank lines around headings and lists, nested list
  indentation, and horizontal rules.
- Whether list items end with periods, and whether a sentence that opens
  with an API kind is clear.
- Bold or italics used for code, and whether the word "resource" is
  ambiguous in context.

`APIObjects` cannot tell a general discussion of `service accounts` from a
reference to the ServiceAccount kind, so it flags only the forms the guide
rules out. `Headings` uses Vale's sentence-case check, which passes a
heading when 80 percent of its words are in the right case, so a long
heading with one stray capital can slip by.

## Sources

The rules come from the
[Kubernetes documentation style guide](https://kubernetes.io/docs/contribute/style/style-guide/)
and the
[content guide](https://kubernetes.io/docs/contribute/style/content-guide/),
by the Kubernetes Authors, licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see the
[kubernetes/website license](https://github.com/kubernetes/website/blob/main/LICENSE)).
Each rule restates its guidance in this package's own words, and some lists
are extended with terms of the same kind. See NOTICE. This package is not
endorsed by or affiliated with the Kubernetes project.

## Development

`./test.sh` runs each rule's own cases with `vale test --coverage`, then
checks `fixtures/page.md` against the golden file in `testdata/` and
requires its rewrite in `fixtures/clean/` to pass clean. `./test.sh -u`
rewrites the golden file. The script expects a Std checkout beside this
repository, or `STD` pointing at its `Std` directory, and `vale test` needs
Vale 3.24.0 or later.
