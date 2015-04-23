Q: Which aligners does CIRCexplorer support now?

A: The latest CIRCexplorer supports TopHat/TopHat-Fusion and STAR.

Q: The famous circular RNA CDR1as is not in my results even though I have the CDR1 annotation in the ref.txt. Why?

A: Firstly, CDR1as is cell-specific expressed and it could not be detected in many cell lines. Secondly, the boundaries of CDR1as and CDR1 are not consistent, and CIRCexplorer will output all the circular RNAs with exactly same boundaries with gene annotations. If you want to get circular RNAs with inaccurate boundaries, you could add the --no-fix option, but please notice that the permitted bias is +/-10bp.