TEX = main.tex
JOB = main
BUILD_DIR = build
OUTPUT_DIR = output

.PHONY: pdf

pdf:
	mkdir -p $(BUILD_DIR) $(OUTPUT_DIR)
	pdflatex -halt-on-error -interaction=nonstopmode -output-directory=$(BUILD_DIR) $(TEX)
	if [ -f $(BUILD_DIR)/$(JOB).bcf ] && command -v biber >/dev/null 2>&1; then biber --input-directory $(BUILD_DIR) --output-directory $(BUILD_DIR) $(JOB); fi
	pdflatex -halt-on-error -interaction=nonstopmode -output-directory=$(BUILD_DIR) $(TEX)
	pdflatex -halt-on-error -interaction=nonstopmode -output-directory=$(BUILD_DIR) $(TEX)
	cp $(BUILD_DIR)/$(JOB).pdf $(OUTPUT_DIR)/$(JOB).pdf
