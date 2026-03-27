# Getting Started

This guide explains how to set up your local environment and run your first Gardin API sample.

---

## Prerequisites

### Jupyter notebooks

- [Google Colab](https://colab.research.google.com/) (google account required)

OR

- [Python](https://www.python.org/downloads/) 3.11 or later
- [pip](https://pip.pypa.io/en/stable/)
- [Jupyter](https://jupyter.org/install) for the interactive notebooks

### Python samples

- Python 3.11 or later
- [pip](https://pip.pypa.io/en/stable/)

### TypeScript samples

- [Node.js](https://nodejs.org/) 20 LTS or later

---

## Setting up your credentials

### Jupyter notebooks

- Modify the credentials at the top of the notebook to use your own Client Id and Client Secret

### Python and TypeScript samples

1. Copy the environment template in the samples directory:

   ```bash
   cp .env.example .env
   ```

2. Open `.env` and fill in your Gardin Client Id and Client Secret:

   ```env
   GARDIN_CLIENT_ID=your_client_id_here
   GARDIN_CLIENT_SECRET=your_client_secret_here
   ```

3. **Never commit `.env` to version control.** It is listed in `.gitignore` and must stay local.

---

## Running a Jupyter notebook

Each notebook under `notebooks/python/` contains its own `README.md` with specific instructions. They are usually accompanied by a Google Colab link to run the notebook online.

To run the notebook locally, follow the instructions:

```bash
cd notebooks/python
jupyter notebook
```

Then open the `.ipynb` file from the Jupyter interface in your browser.

---

## Running a Python sample

COMING SOON

---

## Running a TypeScript sample

COMING SOON

---

## Repo structure at a glance

```
gardin-api-code-samples/
├── README.md                 # Repo overview and roadmap
├── docs/
│   ├── getting-started.md    # This file
├── notebooks/                # Introductory notebooks
└── samples/
    ├── python/               # Python samples (COMING SOON)
    ├── typescript/           # TypeScript samples (COMING SOON)
    └── .env.example          # Credential template — copy to .env
```

---

## Next steps

- Browse [`notebooks/README.md`](../notebooks/README.md) for an introduction to interactive data exploration.
- Browse [`samples/python/README.md`](../samples/python/README.md) for planned Python scripts.
- Browse [`samples/typescript/README.md`](../samples/typescript/README.md) for planned TypeScript scripts.
