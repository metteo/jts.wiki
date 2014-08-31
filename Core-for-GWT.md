JTS Core project build process contains additional stages which strip it down so it's possible to run it in GWT:

1. **Preprocessing.** Methods which are not available are removed/replaced with similar ones.
   * clone() is commented out and occurrences where replaced with equivalent copy()
   * IO method / class usage is removed/replaced with compatible equivalents.
2. **Exclusion.** Classes which are unneeded in GWT are excluded from final JAR. This only happens when assembly is build. During regular build classes are not excluded because they may be required in dependent projects. Sample classes:
   * File access related
3. **Super sourcing.** APIs used in the core which have a replacement in GWT are abstracted into separate class, which is super sourced in JTS GWT project. Also classes missing from GWT emulation but simple enough to implemented are provided.
   * DecimalFormat in JVM replaced with NumberFormat in GWT
   * java.io.Writer and java.io.StringWriter super sources.