---
title: 'Reference'
---

## Glossary

[API (Application Programming Interface)]{#api}
:   A structured interface that allows software such as OpenRefine to request data from or interact with an external web service over URLs, typically returning structured formats such as [JSON](#json) or XML. See the [OpenRefine documentation on fetching URLs](https://openrefine.org/docs/manual/columnediting#add-column-by-fetching-urls).

[array]{#array}
:   An ordered list of values enclosed in square brackets and separated by commas (for example, `["a", "b", "c"]`). In OpenRefine, arrays are produced and manipulated inside [GREL](#grel) [transformations](#transformation) (such as `value.split("|")`), and must be joined back into a string before being stored in a cell. See the [OpenRefine expressions documentation](https://openrefine.org/docs/manual/expressions).

[clustering]{#clustering}
:   An OpenRefine feature that groups similar but inconsistently formatted values in a column (such as variant spellings or punctuation of names) so you can merge them into a single standard value. See [Cluster and edit](https://openrefine.org/docs/manual/cellediting#cluster-and-edit) and [Clustering in depth](https://openrefine.org/docs/technical-reference/clustering-in-depth).

[delimiter]{#delimiter}
:   A character (such as a comma `,`, tab, or pipe `|`) used to mark the boundary between fields in a text file or between multiple values stored inside a single cell; also called a *separator*. Choosing a delimiter that does not appear inside your data values avoids unintended splits. See [importing data](https://openrefine.org/docs/manual/starting#create-a-project-by-importing-data) and [splitting multi-valued cells](https://openrefine.org/docs/manual/cellediting#split-multi-valued-cells).

[extension]{#extension}
:   An add-on package that extends OpenRefine with extra features, such as additional [reconciliation](#reconciliation) options, import/export formats, or custom functions. See [Installing extensions](https://openrefine.org/docs/manual/installing#installing-extensions).

[facet]{#facet}
:   A summary view of the values in a column (such as a list of unique text values with counts, or a numeric/date range) shown in OpenRefine's left-hand panel. Facets let you explore data distributions, restrict operations to matching [rows](#row) or [records](#record), and edit matching values in bulk. See the [OpenRefine facets documentation](https://openrefine.org/docs/manual/facets).

[filter]{#filter}
:   A tool in OpenRefine's left-hand panel that restricts the displayed table to rows whose cells in a chosen column match a text substring or [regular expression](#regular-expression). Operations run while a filter or [facet](#facet) is active apply only to the matching subset. See [Text filter](https://openrefine.org/docs/manual/facets#text-filter).

[GREL (General Refine Expression Language)]{#grel}
:   OpenRefine's built-in expression language for writing custom [transformations](#transformation), [facets](#facet), and URL queries. See the [GREL documentation](https://openrefine.org/docs/manual/grel) and [GREL functions reference](https://openrefine.org/docs/manual/grelfunctions).

[HTTP header]{#http-header}
:   A metadata name–value pair sent with an HTTP/HTTPS web request or response (distinct from a table's column headers/field names). For example, the [`User-Agent`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/User-Agent) HTTP header identifies the client software and optional contact email when querying an [API](#api). See [MDN HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers).

[JSON (JavaScript Object Notation)]{#json}
:   A lightweight, text-based data-interchange format using key–value pairs and lists. OpenRefine uses JSON both to store [Undo/Redo operation histories](https://openrefine.org/docs/manual/running#history-undoredo) and when [parsing](#parsing) responses returned by web [APIs](#api) via `parseJson()`. See [Format-based GREL functions](https://openrefine.org/docs/manual/grelfunctions#format-based-functions-json-html-xml).

[parsing]{#parsing}
:   The process of analysing a raw file or text string according to structural rules (such as [delimiters](#delimiter), character encoding, or [JSON](#json)/HTML/XML syntax) so software can break it into structured parts like rows, columns, or fields. In OpenRefine, parsing happens both when [importing a file](https://openrefine.org/docs/manual/starting#create-a-project-by-importing-data) and when extracting data with [format-based functions](https://openrefine.org/docs/manual/grelfunctions#format-based-functions-json-html-xml) such as `parseJson()` and `parseHtml()`.

[reconciliation]{#reconciliation}
:   The process of matching text values in an OpenRefine column against an authoritative external dataset or vocabulary (such as Wikidata or VIAF) to standardise labels and retrieve persistent identifiers. See the [OpenRefine reconciling documentation](https://openrefine.org/docs/manual/reconciling).

[record]{#record}
:   In OpenRefine's *Records* mode, one or more consecutive [rows](#row) grouped together as a single logical entry based on a non-blank key value in the first column (followed by rows whose first-column cell is blank, such as after splitting multi-valued cells). See [Rows vs. Records](https://openrefine.org/docs/manual/exploring#rows-vs-records).

[regular expression]{#regular-expression}
:   A concise pattern notation used to match, search, or replace text strings according to rules rather than exact literal characters. Regular expressions can be used in OpenRefine [filters](#filter) and [GREL](#grel) expressions. See the [Library Carpentry regular expressions lesson](https://librarycarpentry.org/lc-data-intro/01-regular-expressions.html).

[row]{#row}
:   A single horizontal line of cells across the columns in an OpenRefine project table. In *Rows* mode, every row is treated independently, whereas in *Records* mode multiple rows can belong to one [record](#record). See [Rows vs. Records](https://openrefine.org/docs/manual/exploring#rows-vs-records).

[transformation]{#transformation}
:   An operation that systematically modifies cell values in a column—either via built-in *Common transforms* (such as trimming whitespace or changing case) or via custom [GREL](#grel) expressions. See [Transform](https://openrefine.org/docs/manual/cellediting#transform).


