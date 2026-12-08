# arun

dual degree student (b.tech cse + ms by research) at iiit hyderabad, and undergraduate
researcher at cvit with prof. p. j. narayanan. i like finding out how things work by
building them from scratch and measuring them against the real thing: gpu kernels against
cublas and nccl, a serving engine against hugging face, a raft store under simulated faults.

## research

vision-language models: where a model needs to look, and when zooming in pays for its cost.
one finding so far: qwen-vl models find a target at about 6.5 px but only answer about it
reliably at about 23.4 px, so finding comes before reading. also fault injection for ml
training libraries (does resume after a crash equal a run that never crashed?). the repos
are private until the work is out.

## gpu and ml systems

| project | what it is | a number |
|---|---|---|
| [flash-attention](https://github.com/arun0786-co/flash-attention) | flashattention-2 forward and backward in cuda on turing tensor cores | 2.1x faster forward, 35 mb instead of 6.4 gb at n = 8192 |
| [cuda-gemm](https://github.com/arun0786-co/cuda-gemm) | matrix multiply from a naive kernel to tensor cores, one change at a time | 87% of cublas fp32 on a 2080 ti |
| [ddp-from-scratch](https://github.com/arun0786-co/ddp-from-scratch) | data-parallel training on 4 gpus in plain cuda, own ring all-reduce | within 2% of nccl at 256 mb |
| [llm-inference-engine](https://github.com/arun0786-co/llm-inference-engine) | llm serving: paged kv cache, prefix caching, continuous batching, speculative decoding | 3,370 tok/s on a t4, 9x transformers generate |
| [gpu-sim](https://github.com/arun0786-co/gpu-sim) | cycle-level simt gpu simulator in c++, validated on two real gpus | picks the faster kernel in 10 of 10 pairs |
| [gaussian-splat-trainer](https://github.com/arun0786-co/gaussian-splat-trainer) | 3d gaussian splatting with hand-written metal and cuda kernels | truck psnr 25.42 (paper 25.19) |
| [macrograd](https://github.com/arun0786-co/macrograd) | autograd on tensors in pure python, no numpy; trains a cnn, a tiny gpt and an lstm | 97% on optdigits |

## systems

| project | what it is | a number |
|---|---|---|
| [raft-kv](https://github.com/arun0786-co/raft-kv) | raft key-value store in rust, tested by deterministic fault simulation | 20,000 runs, 0 linearizability violations |
| [limit-order-book](https://github.com/arun0786-co/limit-order-book) | price-time matching engine in c++, replayed on a real nasdaq day | 39.4m msgs/s, p99 83 ns |
| [minisql](https://github.com/arun0786-co/minisql) | sql database in rust: b+tree, wal, crash recovery, checked against sqlite | |
| [osm-routing-engine](https://github.com/arun0786-co/osm-routing-engine) | road routing on openstreetmap, contraction hierarchies | 19 us per query |
| [ipm-solver](https://github.com/arun0786-co/ipm-solver) | interior point lp/qp solver from scratch | 90 of 91 netlib problems |

## data

- [golden-hour](https://github.com/arun0786-co/golden-hour): drive time to emergency care for 39.1m people in telangana, and which health centres to upgrade first
- [embedding-map](https://github.com/arun0786-co/embedding-map): all 3.26m arxiv papers as one zoomable map in the browser
- [power-demand-forecast](https://github.com/arun0786-co/power-demand-forecast), [ab-testing](https://github.com/arun0786-co/ab-testing), [heart-sounds](https://github.com/arun0786-co/heart-sounds)
- finance: [pairs-trading](https://github.com/arun0786-co/pairs-trading), [mc-portfolio-risk](https://github.com/arun0786-co/mc-portfolio-risk), [market-making-sim](https://github.com/arun0786-co/market-making-sim), [dcf-valuation](https://github.com/arun0786-co/dcf-valuation)

## course work

operating systems and networks (xv6 schedulers, demand paging, a shell, reliable udp, a
distributed document system), computer graphics (opengl town, an 11-a-side football game),
software systems (fest events platform), digital image processing. each repo says which
course it started in and what i added after.

## also

- [sos](https://arun0786-co.github.io/sos/): the pencil game in the browser, with a computer player
- [metafam](https://github.com/arun0786-co/metafam-precogtask): knowledge graph rule mining and link prediction (transe, r-gcn from scratch)
