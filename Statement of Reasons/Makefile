TEX = main.tex
JOB = main
BUILD_DIR = build
OUTPUT_DIR = output
ROOT_ARTIFACT_EXTENSIONS = aux bbl bcf blg fdb_latexmk fls log out pdf run.xml synctex.gz toc

.PHONY: pdf clean-root-artifacts

clean-root-artifacts:
	for ext in $(ROOT_ARTIFACT_EXTENSIONS); do rm -f "$(JOB).$$ext"; done
	rm -f "$(JOB).synctex(busy)"

pdf: clean-root-artifacts
	mkdir -p $(BUILD_DIR) $(OUTPUT_DIR)
	pdflatex -halt-on-error -interaction=nonstopmode -output-directory=$(BUILD_DIR) $(TEX)
	if [ -f $(BUILD_DIR)/$(JOB).bcf ] && command -v biber >/dev/null 2>&1; then biber --input-directory $(BUILD_DIR) --output-directory $(BUILD_DIR) $(JOB); fi
	pdflatex -halt-on-error -interaction=nonstopmode -output-directory=$(BUILD_DIR) $(TEX)
	pdflatex -halt-on-error -interaction=nonstopmode -output-directory=$(BUILD_DIR) $(TEX)
	cp $(BUILD_DIR)/$(JOB).pdf $(OUTPUT_DIR)/$(JOB).pdf
	$(MAKE) clean-root-artifacts
