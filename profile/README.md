## Witnora

**AI products for the relationships that matter, with others and with yourself.**

- [**Ourever**](https://ourever.witnora.com), for the person you love
- **Ahoya**, for the people you know
- [**Dreamchime**](https://dreamchime.com), for the hours you sleep

Founded by [Ziwei Guo](https://ziweiguo.com).

### Open source from our earlier work

[**witnora-framework**](https://github.com/witnora/witnora-framework) (Apache-2.0) checks what an
AI agent is allowed to do before it acts and independently verifies the result afterwards.
Coverage applies only to action paths that were declared, instrumented and reconciled. It is not a
third-party certification.

<details>
<summary>Verify it yourself, with no account and no network</summary>

```bash
git clone --depth 1 https://github.com/witnora/witnora-framework
cd witnora-framework/packages/witnora-verifier-python
python -m unittest discover -s tests
PYTHONPATH=src python -m witnora_verifier.cli conformance ../../test-vectors/witnora-v0.2-conformance
# {"overall":"PASS","passed":174,"failed":0,"networkUsed":false,...}
```

</details>

---

[witnora.com](https://witnora.com) · ziwei@witnora.com
