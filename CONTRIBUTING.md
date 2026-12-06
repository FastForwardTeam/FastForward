<div align="center">
<img src="https://avatars.githubusercontent.com/u/88992224?s=200&v=4" width="128" />
<h1> FastForward </h1>
<p> Don't waste your time with compliance. FastForward automatically skips annoying link shorteners. </p>



[<img src="https://img.shields.io/github/actions/workflow/status/fastforwardteam/fastforward/main.yml?branch=main&label=Builds&style=for-the-badge" />](https://github.com/FastForwardTeam/FastForward/blob/main/.github/workflows/main.yml)
<a href="https://discord.gg/RSAf7b5njt" target="_blank"> <img alt="Discord" src="https://img.shields.io/discord/876622516607656006?label=Our%20Discord&logo=discord&style=for-the-badge"> </a>
<br> <br>
<a href="https://github.com/FastForwardTeam/FastForward#why-is-fastforward-no-longer-on-the-chrome-web-store"><img src="https://user-images.githubusercontent.com/585534/107280622-91a8ea80-6a26-11eb-8d07-77c548b28665.png" alt="Get FastForward on Chromium based browsers" width="126px"></a>
<a href="https://microsoftedge.microsoft.com/addons/detail/fastforward/ldcclmkclhomnpcnccgbgleikchbnecl"><img src="https://user-images.githubusercontent.com/585534/107280673-a5ece780-6a26-11eb-9cc7-9fa9f9f81180.png" alt="Get FastForward on Microsoft Edge" width="126px"></a>
<a href="https://addons.mozilla.org/firefox/addon/fastforwardteam/"><img src="https://user-images.githubusercontent.com/585534/107280546-7b9b2a00-6a26-11eb-8f9f-f95932f4bfec.png" alt="Get FastForward for Firefox" width="126px"></a> 
</div>

# Contributing to FastForward
Thanks for taking the time to contribute to FastForward, it is volunteers like you who make this project possible.

## Contributing bypasses

### Making the bypass
Initially, you may use the custom bypasses section on the extension's settings page to test out and formulate your bypass, but after that we recommend using a code editor like [VSCode](https://code.visualstudio.com/download)/[Codium](https://vscodium.com/#install).

### Submitting a Pull Request

When submitting a pull please take care that:
- Your code follows [the code style](docs/CODE_STYLE.md#code-style)
- Commit messages should be descriptive
- If it's a small change [squash all your commits](docs/Git_CLI.md#squashing-commits)
- Follow the pull request template

Consider joining the [Discord](https://discord.gg/RSAf7b5njt) so that we can discuss the PR in real time.

## Getting started

1. Fork `FastForwardTeam/FastForward` and clone your fork.
2. Install dependencies from the repository root with `npm ci`.
3. Create a descriptive branch for your change.
4. Follow [DEVELOPER.md](DEVELOPER.md) to build and load the extension locally.
5. Run `npm run lint`, build the relevant browser target, and test your change.
6. Push the branch to your fork and open a pull request against `main`.

Keep commits focused and use descriptive commit messages. Link the related issue in the PR description and complete the pull-request template, including the browsers you tested. Documentation-only changes can note that browser testing was not applicable.
