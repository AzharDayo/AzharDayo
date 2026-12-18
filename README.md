<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2600&pause=1200&color=2EC4A6&center=true&vCenter=true&width=530&height=54&lines=%24+whoami+%E2%86%92+azhar;trace+the+bug+%C2%B7+test+the+fix;can+an+AI+patch+earn+your+trust%3F" alt="Azhar's terminal • Trace the bug, test the fix" />

# Azhar Ali
**Computer Science at Sukkur IBA University** · Pakistan

[Portfolio](https://azharalidayo.me/) &nbsp; / &nbsp; [LinkedIn](https://www.linkedin.com/in/azhar-ali-994242330) &nbsp; / &nbsp; [Email](mailto:azharalidayo10@gmail.com) &nbsp; / &nbsp; [Try the challenge ↓](#challenge)

</div>

I build desktop and mobile software in **C++, Java and Python**. I like tracing a bug from what a user sees all the way down to what the machine does. That curiosity took me from x86 assembly to a question about AI.

### How much control should a coding agent have?

I'm building **OSCAR AI**, a local experiment in AI-assisted code review. One model takes three roles. A planner outlines the fix, a developer drafts it, and a reviewer looks for failure cases. I get the diff and decide whether to save a separate copy.

<details>
<summary><b>🔐 Inspect the trust boundaries</b></summary>

- **Input** · The file goes to a local model. Comments inside it can contain misleading instructions.
- **Verification** · Python checks syntax without running the candidate. A reviewer using the same model can miss the same bug.
- **Control** · I keep the original file intact. A rejected review blocks export, and a changed source invalidates the proposal.

</details>

### Selected work

| Project | Engineering problem |
| --- | --- |
| ♟ **Chess** · Java | Which moves leave the king in check? I built move validation and a turn-based GUI. |
| 🐍 **Snake** · Java | How do you speed up a game without losing collision checks? I wrote the game loop and score tracking. |
| 💱 **Currency converter** · C++ | What happens when a rate request fails? I worked on API integration, input validation and error handling. |
| 💬 **Instant messaging** · Mobile | I worked with sockets, group conversations and multimedia messages. |

[Explore the projects on my portfolio →](https://azharalidayo.me/#projects)

<a id="challenge"></a>

### ⚡ Debug challenge

An AI proposes this fix for an empty list. **Would you approve it?**

```python
def average(values):
    return sum(values) / len(values) if sum(values) else None
```

<details>
<summary><b>Reveal a failing input</b></summary>

Try `average([-5, 5])`. The sum is zero, so the function returns `None`. The correct average is `0.0`. The code confused an empty list with a zero sum.

</details>

<details>
<summary><b>See the patch and regression tests</b></summary>

```python
def average(values):
    return sum(values) / len(values) if values else None

assert average([]) is None
assert average([-5, 5]) == 0.0
assert average([2, 4]) == 3.0
```

This is why I want coding agents to show the tests behind a proposed fix.

</details>

---

**Open to remote collaborations** · Software development, defensive security and AI tooling  
English · Urdu · Sindhi
