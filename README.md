# Food Logo Image Lab

A small Python learning project about **text tokens, image processing, and
automation**, using imaginary food-company logos. You build it with an AI
assistant as a tutor and coding partner: ask questions, make small changes,
and run the code to see what you learned.

**Fred and GitHub Copilot (the AI in the GitHub app) are working on this as
developer colleagues.** Fred guides the project and learns by running and
changing the code; Copilot helps explain ideas and build the changes together.

This free, local demo draws simple logos with Pillow and saves a PNG,
thumbnail, and JSON manifest. It does **not** use a trained AI image model.
The value is learning how Python can turn repeatable input data into useful
files and how to inspect each step.

## Text tokens and token IDs

A **token** is a piece of text; a **token ID** is the number assigned to it by
a vocabulary. In our toy example, `sunny` might get ID `0`; the same word gets
the same ID in that vocabulary. IDs are labels, not learned meanings. This
teaches basic tokenization—not a trained ML tokenizer such as BPE.

The project has two related but separate paths:

```text
brand words -> toy tokenizer -> tokens and IDs (for learning)
brand settings -> Python drawing -> Pillow resize -> logo files (automation)
```

The text IDs do **not** create the image. A real image model would be a
separate future step.

## Set up and run

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m food_logo_lab --name "Sunny Spoon" --food tomato --style garden
```

The logo, thumbnail, and manifest are saved in `output/`. To create several,
edit `examples/brands.json` and run:

```powershell
python -m food_logo_lab --batch examples/brands.json --output-dir output/brands
```

## Learn by building

1. Run the command and open the logo and JSON manifest.
2. Change the brand name; compare `tokens` and `token_ids`. Notice repeated
   words reuse an ID.
3. Change a color in `food_logo_lab/generator.py`; run again to see how code
   controls the picture.
4. Add an entry to `examples/brands.json`; run the batch command to automate
   logo files for multiple brands.
5. Ask the AI assistant for an explanation or hint, make a small change, and
   run it yourself. Learning comes from connecting your edit to its result.

**Why Python here?** This project focuses on processing data and automating
repeatable image/file tasks. HTML, CSS, and JavaScript are better suited to
building the interactive website people use in a browser. They are different
tools for different goals; this project is intentionally about Python, not
front-end development.

Run the tests with `python -m unittest discover -s tests -v`.
