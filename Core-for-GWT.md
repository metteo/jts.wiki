JTS Core project build process contains additional stages which strip it down so it's possible to run it in GWT:

1. **Preprocessing.** Methods which are not available are removed/replaced with similar ones.
   * clone() is commented out and occurrences where replaced with equivalent copy()
   * IO method / class usage is removed/replaced with compatible equivalents.
2. **Copying with Exclusion.** Classes which are unneeded in GWT are excluded during copying to JTS GWT project. Sample classes:
   * File access related
   * JVM specific like Memory monitoring class
3. **Super sourcing.** APIs used in the core which have a replacement in GWT are abstracted into separate class, which also exists in JTS GWT project. Also classes missing from GWT emulation but simple enough to implement are provided as super source implementations.
   * DecimalFormat in JVM replaced with NumberFormat in GWT
   * java.io.Writer and java.io.StringWriter super sources.