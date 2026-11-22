# arun

student at iiit hyderabad. i like finding out how things work by building them from
scratch and then measuring them: gpu kernels, inference engines, operating systems,
routing, solvers.

## things i'd show first

| project | what it is | a number |
|---|---|---|
| [geofm-infer](https://github.com/arun0786-co/geofm-infer) | whole scene inference for geospatial foundation models (prithvi) that skips cloudy and empty tiles | 2.75x faster than terratorch on a sentinel-2 scene, same answer |
| [cuda-gemm](https://github.com/arun0786-co/cuda-gemm) | cuda matrix multiply from a naive kernel up to tensor cores | 87% of cublas fp32 on a 2080 ti |
| [custom_lstm_engine](https://github.com/arun0786-co/custom_lstm_engine) | lstm forward + backward from scratch in c++ and cuda, checked against torch | as fast as cudnn through pytorch for medium and big layers |
| [llm-inference-engine](https://github.com/arun0786-co/llm-inference-engine) | llm serving in pytorch: paged kv cache, prefix caching, continuous batching, speculative decoding | |
| [osm-routing-engine](https://github.com/arun0786-co/osm-routing-engine) | road routing on openstreetmap in c++, contraction hierarchies | 19 us per query |
| [ipm-solver](https://github.com/arun0786-co/ipm-solver) | interior point lp/qp solver from scratch | 90 of 91 netlib problems |
| [macrograd](https://github.com/arun0786-co/macrograd) | autograd on tensors in pure python, trains a tiny gpt | |

## course work

operating systems and networks (xv6 schedulers, demand paging, a shell, reliable udp),
computer graphics (opengl town), software systems (fest events platform), digital image
processing. each repo says which course it started in and what i added after.

## also

- [sos](https://arun0786-co.github.io/sos/): the pencil game in the browser, with a computer player
- [metafam](https://github.com/arun0786-co/metafam-precogtask): knowledge graph rule mining and link prediction (transe, r-gcn from scratch)
- finance side projects: backtests, risk models, a dcf model
