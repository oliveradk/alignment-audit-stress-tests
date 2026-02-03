Copy plot files from results/ to the paper repository at ../paper-stress-testing-alignment-auditing/results/

When invoked:
1. If arguments are provided (e.g., `/move-plots best_score_plot.png performance_drop.png`), copy those files directly from results/ to the paper directory
2. If no arguments are provided:
   - List all .png files in results/ (not subdirectories)
   - Ask the user which files they want to copy
   - Copy the selected files

After copying, confirm which files were copied successfully.
