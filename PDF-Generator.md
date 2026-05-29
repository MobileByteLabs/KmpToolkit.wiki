# cmp-pdf-generator

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-pdf-generator?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-pdf-generator)

Cross-platform PDF generation — HTML, Markdown, DSL → File / ByteArray / URI / Share / Print.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-pdf-generator:$kmptoolkit")
```

## Usage

```kotlin
import com.mobilebytelabs.kmptoolkit.pdfgenerator.*

// HTML
val pdfBytes: ByteArray = PdfGenerator.fromHtml("<h1>Hello</h1><p>World</p>")

// Markdown
PdfGenerator.fromMarkdown("# Hello\n\nWorld").saveTo("report.pdf")

// DSL
val pdf = pdf {
    page {
        title("Quarterly Report")
        paragraph("Generated at ${Clock.System.now()}")
        table(headers = listOf("Metric", "Value")) {
            row("Revenue", "$1.2M")
            row("Growth",  "+12%")
        }
    }
}
pdf.shareViaSystemShareSheet()
```

## Outputs

| Method | Returns |
|---|---|
| `.toByteArray()` | Raw PDF bytes |
| `.toFile(path)` | `File` (JVM) / equivalent (other platforms) |
| `.toUri()` | Platform URI for SAF / Files app |
| `.shareViaSystemShareSheet()` | Hands off to `cmp-share` |
| `.print()` | Native print dialog |

See [`cmp-pdf-generator/README.md`](https://github.com/MobileByteLabs/KmpToolkit/blob/development/cmp-pdf-generator/README.md) for the full DSL + per-platform renderer details.

## Platforms

Android · iOS · macOS · JVM Desktop · JS · wasmJs · Linux · Windows.
