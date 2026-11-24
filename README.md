# MCPSIM KG Sources

This repository contains the prepared inputs used to build the API knowledge graph in [MCPSIM Framework](https://github.com/hjchae0921/MCPSIM_Framework).

| Input | Files |
|---|---:|
| Python source | 21 |
| C++ declarations | 92 |
| Python-to-C++ bindings and headers | 18 |
| Public API export metadata | 5 |
| Prepared demo notebooks | 22 |
| **Total** | **158** |

The [source manifest](referenced_sources/binding_sources.json) records the upstream URLs, pinned commits, file roles, and SHA-256 digests. The demo inputs are the exact prepared notebooks consumed by the graph builder. Their source URLs point to the upstream Python examples.

## Rebuild the graph

Use any Python environment with NumPy and the C++ parser dependencies shown below. Clone both repositories into the same parent directory.

```bash
git clone https://github.com/hjchae0921/MCPSIM_KG_Sources.git
git clone https://github.com/hjchae0921/MCPSIM_Framework.git
git -C MCPSIM_Framework checkout 38ea7f5a9c2afb108b9d382bc4b4d5d33296f4b8

python -m pip install numpy 'tree-sitter==0.25.2' 'tree-sitter-cpp==0.23.4'
cd MCPSIM_Framework/2_Coder
python -m knowledge_graph.build \
  --sources ../../MCPSIM_KG_Sources/referenced_sources \
  --output ../../mcpsim-kg-rebuilt
```

The builder verifies each input against the Framework manifest before reading it. It produces `api_graph.json` and `api_names.json` locally. The verified graph contains **1,402 nodes and 2,237 relationships**. The Framework repository also provides the prebuilt graph and retrieval embeddings.

## Upstream licenses

DOLFINx, Basix, and UFL source and derived examples retain their upstream notices. See [NOTICE](NOTICE.txt), the [source manifest](referenced_sources/binding_sources.json), and the [upstream license texts](licenses/).
