ficha:
	git log -1 --date=short --format=format:'\newcommand{\RevisionInfo}{%h}' > edlab-git.sty
	latexmk -lualatex -interaction=nonstopmode FICHA.tex
clean:
	-rm -f *.aux *.log *.fls *.fdb_latexmk edlab-git.sty
