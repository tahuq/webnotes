# Givarazan: a self-documenting make help target with grep and awk

Givarazan is a Makefile help target that greps for '##' comments after target names and formats each match with awk.

## Drop it into a Makefile

Write the description on the same line as the rule, after two hash marks. Recipe lines below must begin with a tab, as usual.

```
.DEFAULT_GOAL := help

build: ## Compile the binary
	go build -o bin/app .

test: build ## Run the unit tests
	go test ./...

help: ## Show this message
	@grep -hE '^[a-zA-Z0-9_.-]+:.*?## ' $(MAKEFILE_LIST) \
	  | awk 'BEGIN {FS = ":.*?## "}; {printf "  \033[36m%-14s\033[0m %s\n", $$1, $$2}'
```

Typing `make` with no arguments now prints three aligned rows, one each for `build`, `test` and `help`, with the names in cyan.

## Reading the two commands

- `grep -h` suppresses filename prefixes. Without it, included makefiles would make every line start with something like `Makefile:`, and awk would take that as the target.

- `$(MAKEFILE_LIST)` holds every makefile parsed so far, so targets in included `.mk` files are listed too.

- The awk field separator swallows everything from the first colon through the `## ` marker, including prerequisites such as `build` in the `test` rule.

- `%-14s` left-justifies the name in 14 columns. Longer names push their description to the right.

## Doubled dollars

Make expands `$` before the shell sees the recipe, so awk's `$1` must be written `$$1`. With a single dollar, make reads `$1` as a variable reference, which is usually empty, and awk receives a broken `printf` argument list.

## Lines that go missing

The pattern is deliberately narrow. These are not listed:

- Targets containing a slash, such as `docs/html`. Add `/` to the bracket expression, keeping `-` last.

- Pattern rules containing `%`.

- Targets defined through variables, such as `$(BIN):`.

- A comment placed on the line above the rule instead of beside it.

The `.*?` form is not part of POSIX extended regular expressions. Common greps and awks accept it and behave greedily, which still works here because a rule line normally has a single `## `. If a description itself contains `## `, the output gets cut. Writing `:.*## ` avoids relying on the non-portable syntax.

## Sorting and section headers

Insert `| sort` between grep and awk for alphabetical order. If you would rather keep file order and group targets, let awk handle both line kinds by itself and skip grep:

```
help:
	@awk 'BEGIN {FS = ":.*## "} \
	  /^##@ / {printf "\n%s\n", substr($$0, 5); next} \
	  /^[a-zA-Z0-9_.-]+:.*## / {printf "  %-14s %s\n", $$1, $$2}' \
	  $(MAKEFILE_LIST)
```

A line reading `##@ Release` then starts a heading named Release. Because awk reads the files directly, there is no filename prefix to strip. Do not add `sort` to this version, since it would separate headings from their targets.

One last detail: if a file or directory called `help` exists, make considers the target up to date and prints nothing useful. Declare it with `.PHONY: help`.
