# Network congestion lab

Simulates every packet on a shared link.

![Tool](report/figures/tool.png)

## Features

- Three sending rules: Reno, CUBIC, and delay-based
- Simple queue and CoDel queue
- Speed under loss agrees with a known formula within 9%

## Results

| Queue | Typical wait with CUBIC | Link used |
|---|---|---|
| Simple | 145 ms | 100% |
| CoDel | 7 ms | 100% |

Method and limits: [report](report/report.pdf).

## Run it

Needs Node.js 22 or newer. There are no packages to install.

```
npm start              # http://127.0.0.1:4407
npm test
npm run experiments
```

The rules are simplified versions of the real protocols. No real network was tested.

Developed with AI assistance (Claude).
