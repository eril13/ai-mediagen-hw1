# Bohol underwater postcards with Sana on Nebius

Homework 1 of DataTalksClub's Production AI Agents for Generative Media.

10 watercolor postcards of marine animals I saw while diving in Bohol,
generated in one run with Sana 1600M (1024px) on an H100 DevLab (Nebius, eu-north1).

| Measure | Value |
|---|---|
| Startup (create to JupyterLab ready) | 720 s |
| Model load | 164 s |
| Median generation time per image | 0.72 s |
| Price (DevLab, regular) | $4.51/hour |
| Fixed cost per run | $1.107 |
| Cost per image (generation only) | $0.00090 |
| Projected cost per image at N = 1000 | $0.0020 |

Times per image are in `times.json`. The notebook is the course's lesson 02 DevLab notebook
with an added cell that generates the 10 postcards.

![turtle](homework-results/asset_01.png)

Sana handled well-known animals like the green sea turtle and the seahorse,
but struggled with specific species: the frogfish and several nudibranchs didn't look like the real animals.
A general image model seems to know common subjects better than niche reef species,
so species-accurate results would likely need reference images or a fine-tuned model.
