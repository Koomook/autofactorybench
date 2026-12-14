# AutoFactory-Bench

What should a coding agent be able to do on a factory floor? Propose one task and tell us how we could tell if it worked. A description is enough. You can write in English or Korean.

**[Submit a task →](CONTRIBUTING.md)** · [한국어로 과제 제안하기](CONTRIBUTING.ko.md) · [Example](examples/mixed-trays.md) · [Results and replays](https://autofactorybench.com/)

## What we test

AutoFactory-Bench runs agent-written PLC programs in simulated factories. We check what the equipment actually does. A conveyor might send every part to the right bin during normal operation. What happens if the bin fills halfway through a batch?

We welcome problems from manufacturing teams, researchers and builders. Start with a situation you can describe publicly, the signals or observations available to the agent, and a result someone else could verify.

## From a proposal to a benchmark

1. **Propose.** Open a pull request with one Markdown file. [Check existing proposals](https://github.com/Koomook/autofactorybench/pulls) first.
2. **Review.** The maintainer checks relevance, reproducibility, permission to share and overlap with existing tasks. We may ask for a smaller test case or clearer criteria in the PR.
3. **Accept.** A merged PR adds your proposal to the [public task collection](tasks/). Your PR records your contribution.
4. **Validate.** A proposed task enters a scored release only after the evaluation environment and checks are implemented and verified. Look for a release link on the proposal.

**Everything in a pull request is public**, including its history. Use fictional examples. Keep plant records, credentials, personal information and confidential designs out of this repository.

## Research

*AutoFactory-Bench: Safety-Gated Evaluation of Coding Agents for PLC Control* has been accepted for presentation at the [AAAI 2027 AI4Factory workshop](https://openreview.net/group?id=AAAI.org/2027/Workshop/AI4Factory).

이 저장소는 제조 현장의 문제를 공개 과제로 제안하는 곳입니다. 시뮬레이터나 채점 코드가 없어도 됩니다. 운영자가 PR을 검토해 병합하면 제안 목록에 올라갑니다. 평가 환경과 채점 기준을 검증한 과제부터 벤치마크에 반영합니다.
