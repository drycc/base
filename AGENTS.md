# Drycc Base — Agent Instructions

> Component of the Drycc Workflow platform. `../workflow/AGENTS.md` defines
> the platform-wide rules — Language, commit format, design and test
> discipline, the Controller API contract, CI-injected build variables
> (DEV_REGISTRY/CODENAME), and the integration architecture — and they
> apply in full here. This file adds only the rules specific to this
> repository; update it in the same commit that changes them.

## Project

A slimmed-down Debian-based container image used as the basis of Drycc
Workflow and other components. Each Debian version is its own tag; there is
no `:latest` tag. The image provides `install-stack` for drycc stack
installation and `install-packages` as an apt replacement that skips
prompts, cleans apt metadata, and retries failed downloads.

## Build and Test

Makefile targets: `build` (image build via `mkimage` and `podman-import`),
`test-style` (shellcheck in the go-dev image), `test` (= `test-style`),
`publish` (runs `test-style` and `build`, then pushes the image), and
`clean`.
