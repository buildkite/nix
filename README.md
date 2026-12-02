# Buildkite packages for Nix

This flake is the home for Buildkite's public Nix packages.

## Buildkite Agent

### Install with Nix

With Nix flakes enabled:

```sh
nix profile add github:buildkite/nix#buildkite-agent
buildkite-agent --version
```

The package installs the checksum-pinned [Buildkite agent release binary](https://github.com/buildkite/agent/releases).
It does not install a service. For checkouts, provide Git on the agent's PATH
(and OpenSSH for SSH repositories).

The default ref tracks the current manifest on `main`. Use `nix profile list`
to find the entry name, then `nix profile upgrade <name>` to update just that
entry. Pin a revision with `github:buildkite/nix/<commit>#buildkite-agent` or
add the flake as an input and let your `flake.lock` pin it.

The flake supports Linux on amd64 and arm64, and macOS on Apple silicon.

### Use with the NixOS service

The [NixOS Buildkite Agent module](https://search.nixos.org/options?query=services.buildkite-agents)
defaults to `pkgs.buildkite-agent` from your system's nixpkgs. To use the latest
stable Buildkite release published in this flake instead, add
`inputs.buildkite.url = "github:buildkite/nix";` to your system flake, include
`buildkite` in your `outputs` arguments, and add a module to your existing
`nixpkgs.lib.nixosSystem` configuration:

```nix
modules = [
  ./configuration.nix
  ({ pkgs, ... }: {
    services.buildkite-agents.my-agent = {
      tokenPath = "/run/secrets/buildkite-agent-token";
      package = buildkite.packages.${pkgs.stdenv.hostPlatform.system}.buildkite-agent;
    };
  })
];
```

`buildkite` in this example is the flake input, and `tokenPath` points to a token
file provisioned outside the Nix store. If you already configure an agent, set
`package` on that same named instance and keep its existing settings. Omit
`package` to use the nixpkgs binary. The choice is per instance: you can run
both packages under different agent names on the same host, without an overlay.
With either binary, NixOS still manages the service, hooks, and runtime
environment. For SSH checkouts, make sure `openssh` is in the flake-backed
agent's `runtimePackages`; the flake package does not wrap the binary with it.

To update the flake-backed agent, run `nix flake update buildkite` from your
system configuration and rebuild. The nixpkgs-backed agent instead follows your
system's nixpkgs input.

See [Contributing](CONTRIBUTING.md) for development and release details.
