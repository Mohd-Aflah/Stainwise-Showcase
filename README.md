<div align="center">
  <img src="stainwise.svg" alt="Stainwise logo" width="96" />

# Stainwise

**Tissue recognition in colon cancer sections, tested on other hospitals and for shortcuts.**

### [stainwise.aflah.xyz](https://stainwise.aflah.xyz)

No account needed. The model runs in your browser. Works on desktop and phone, in light and dark.

This repository is a showcase. The source code is private.

</div>

---

![A section with the tissue map of the model](screenshots/reader.png)

Models for tissue images often look excellent at the clinic they were trained at and fail at the next one: another laboratory uses stronger dyes, another scanner saves files differently. Stainwise is built around that problem. It learns from two hospitals, is tested on others and on older scans, and shows where it breaks.

**For research and teaching. It is not a medical device.**

## What you can do

### Read a whole section
Move and zoom through eight large sections, hide the map to compare it with the tissue, and click a place to have the model read it again in your browser. Every section says how unsure the model was.

### Test one image
Change the dyes, blur or file quality of an image and watch the answer change. The page shows which training images look most alike.

![One image, changed by hand](screenshots/image.png)

### See every mistake
Four tests, nine tissues, every confusion, and how far the model's certainty can be trusted. Blood, which it has no name for, is a test of its own.

![Results of the tests](screenshots/results.png)

### Stress it
Two tests are repeated with weaker and stronger dyes, blur, lost detail and compressed files.

![Stress test](screenshots/stress.png)

### Compare the experiments
Five recipes, and shortcut models that cannot see tissue at all, with learning curves and settings.

![Experiments](screenshots/experiments.png)

## How it works

![From four open collections to a model in the browser](architecture.svg)

## Results

<!-- results -->

| Recipe | Same clinic | Stanford | Many hospitals | Older scans |
| --- | --- | --- | --- | --- |
| Only the last layer learns | 79.0% | 69.6% | 65.3% | 68.3% |
| All layers learn, no changed colours | 70.2% | 68.6% | 66.9% | 73.1% |
| Dyes made weaker and stronger | 79.4% | 74.3% | 74.5% | 71.0% |
| Dyes, blur, file quality and size of the picture | 79.5% | 78.3% | 74.4% | 72.2% |
| **All those changes, and images from a second hospital**, in use | 88.5% | 96.8% | 96.9% | 74.4% |
| Colours only (shortcut model) | 18.4% | 21.3% | 24.0% | 67.3% |
| Colours only, with a second hospital (shortcut model) | 22.3% | 85.1% | 77.4% | 67.1% |
| Traces of the file format only (shortcut model) | 34.9% | 19.1% | 18.8% | 29.6% |
| Traces of the file format only, with a second hospital (shortcut model) | 33.5% | 28.5% | 19.7% | 26.5% |

Mean of the right answers over the tissues. The recipe in use was chosen with other images, not with these tests.

<!-- end of results -->

**How to read this.** The 97% with many hospitals looks best and proves least. Those images were prepared together with the ones of Stanford, and a model that sees only colours, and no tissue, already reaches 77% there once it has learned from Stanford. The test at the same clinic is the better proof: colours alone reach 22%, this model 88.5%. On older scans from another preparation it falls to 74%, and is far too sure of itself.

**More limits.** The collections do not say which images share a patient, so the true uncertainty is larger than the ranges on the website. Stroma and muscle are hard to tell apart in a small window, which is the most frequent error. Blood, which the model has no name for, is nearly always called dead tissue.

## Automation

- **Training** runs on GitHub: collect 48,455 images, train every recipe, choose one, test once, build the browser files and hand everything over for a person to read.
- **Every change** is tested. The model in the browser must give the answers that Python gave after training.
- **Every day** a check opens the live site and lets the model read an image.

## Documentation

Read the [research paper](https://stainwise.aflah.xyz/docs/paper): question, method, data, results, failures and references.

The full documentation is on the website: [overview](https://stainwise.aflah.xyz/docs/overview), [how to use it](https://stainwise.aflah.xyz/docs/using), [architecture](https://stainwise.aflah.xyz/docs/architecture), [data](https://stainwise.aflah.xyz/docs/data), [the model](https://stainwise.aflah.xyz/docs/model), [testing](https://stainwise.aflah.xyz/docs/testing), [operations](https://stainwise.aflah.xyz/docs/operations), [model card](https://stainwise.aflah.xyz/docs/card) and [limits and licences](https://stainwise.aflah.xyz/docs/limits).

<div align="center">
  <img src="screenshots/phone.png" alt="Stainwise on a phone" width="280" />
</div>

## Built with

Python and PyTorch for training, ONNX for the model file, ONNX Runtime Web in the browser, TypeScript, React and Vite for the website, GitHub Actions for training and checks, Cloudflare Pages for hosting.

The images come from open collections under CC BY 4.0. The [data page](https://stainwise.aflah.xyz/data) names every source.

---

<div align="center">

**[stainwise.aflah.xyz](https://stainwise.aflah.xyz)**

Developed by [Mohd-Aflah](https://aflah.xyz). Contact: [support@aflah.xyz](mailto:support@aflah.xyz)

The source code is private. This repository is a public showcase of the project.

© 2026 Mohammed Aflah. All rights reserved.

</div>
