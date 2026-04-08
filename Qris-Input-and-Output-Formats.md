# Input File Format

The first line of an input file is always ignored. This first line can be thought of as a file title line to be used for labeling the contents of input files at the top level. Use comment lines for other content that should be ignored by Qris.

The first non-blank, non-comment line which follows the first line begins a new [**Citation Line**](https://github.com/paralogismos/qris/wiki/Qris-Input-and-Output-Formats/_edit#citation-format). The **Citation Line** is the source for any number of quotes which follow until the end of the file is reached or a new **Citation Line** is introduced.

Leading and trailing white space is trimmed from input lines and from text elements extracted from input lines.

# File Metadata

Every output file begins with a few fields containing some metadata:
- an empty `TY` field
- optionally a `VL` field containing the name of the directory in which the input file was processed (`-vol` flag)
- a `UR` field containing the name of the file that generated the output file
- optionally an `AD` field containing the date on which the file was processed (`-nods` flag)

# Markup Tokens

Most markup tokens occur at the beginning of a line. These tokens may be preceded by any amount of white space. A few markup tokens occur at the end of a line; these may also be preceded by any amount of white space.

# Comment Lines

Any line beginning with the markup token `##` is a comment line. Comment lines are completely ignored by Qris. They may occur anywhere in a file, including inside of multi-line quotes. Note that the first line of a file is always effectively a comment line since it is always ignored.

# Discard Lines

Any line beginning with the markup token `__` (two underscores) is a discard line. Discard lines are automatically sent to the discard file when Qris processes an input file. Discard lines may occur anywhere in a file, including inside of multi-line quotes.

# Citation Format

Any line beginning with the markup token `<$>` is a **Citation Line**. The first non-blank, non-comment line which follows the first line of a file is a **Citation Line**; this line may optionally begin with `<$>`. A **Citation Line** specifies a source. Any quotes which follow the **Citation Line** will be written to individual quote records in the output file using this source until the end of the file is reached or a new **Citation Line** introduces a new source. 

The entire content of the **Citation Line** is written to the `AB` field of the associated quote records in the output file.

A **Citation Line** must begin with an author name or names. The first name should be formatted as **_LastName, FirstName_** and may be followed by initials or honorifics. Other names may follow in any format. This entire name field is captured as the **Citation Author** and is written to the `A1` field of the associated quote records which do not provide a [**Quote Author Line**](https://github.com/paralogismos/qris/wiki/Qris-Input-and-Output-Formats#quote-authors) tag.

The name field is terminated by a `"` or `{` character. This character indicates the beginning of an article or book title. It is expected that the title information will be followed by publisher information ending in a year of publication. Only the year of publication is parsed from this content.

Qris interprets the last four-digit number (optionally followed by one letter) on the **Citation Line** as the publication year. Other information may follow the publication year on the **Citation Line**; it will not be parsed, but it will be captured in the `AB` field of the associated quote records. The publication year is written to the `Y1` field of the quote record in the output file.

## Citation Note Format

A **Citation Note Line** ending with either of the markup tokens `-nb` or `-nb.` may optionally follow a **Citation Line** but must precede any quotes for that source. The body of a **Citation Note Line** will be associated with all quotes attached to the source specified by the **Citation Line** and written to the `T2` field of these quote records in the output file.

One **Citation Note Line** may follow each **Citation Line**.

# Quote Format

Any number of quotes may follow and be associated with a **Citation Line**. Each of these quotes may be followed by lines which modify or add content to the quote in the output file.

## Quote Line Format

A **Quote Line** is a single line which ends with a page number. A page number is indicated by a tab delimiter between the body of a quote and the page number. Any amount of white space may be placed between the body of a quote and its page number, so long as at least one tab character is used to delimit the fields.

Following the tab delimiter, a page number must begin with a **Page Indicator**, one of: `p`, `pp`, `p.`, or `pp.`. This **Page Indicator** is not case-sensitive. The **Page Indicator** must be followed by at least one space. Finally, the page number may be either a [**Single Page Number**](https://github.com/paralogismos/qris/wiki/Qris-Input-and-Output-Formats/_edit#single-page-number) or a [**Page Range**](https://github.com/paralogismos/qris/wiki/Qris-Input-and-Output-Formats/_edit#page-ranges).

The body of a quote is written to the `T1` field of the associated quote record in the output file.

The page number is written to the `SP` field of the associated quote record in the output file.

### Single Page Number

A **Single Page Number** may be any combination of the numerals `{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, I, V, X, L}`. Roman numerals are not case-sensitive. Any **Single Page Number** may be optionally followed by one or two lowercase `f` characters. A `?` character may be used to indicate that a page number is unknown.

### Page Ranges

A **Page Range** may be written as two [**Single Page Numbers**](https://github.com/paralogismos/qris/wiki/Qris-Input-and-Output-Formats/_edit#single-page-number) separated by a comma or a dash. Spaces may optionally surround a comma or dash in a **Page Range**.

## Multi-Line Quote Format

A **Multi-Line Quote Line** is a single line which begins with the markup token `///`. If a **Multi-Line Quote Line** ends with a page number it is treated as a [**Quote Line**](https://github.com/paralogismos/qris/wiki/Qris-Input-and-Output-Formats/_edit#quote-line-format).

When a **Multi-Line Quote Line** is encountered, subsequent lines are interpreted as belonging to the quote body until a [**Quote Line**](https://github.com/paralogismos/qris/wiki/Qris-Input-and-Output-Formats/_edit#quote-line-format) (ending with a page number) is encountered. Other markup tokens are ignored inside of a multi-line quote.

Each line in the body of a multi-line quote is written to the output file as an individual `T1` field of the quote record.

## Quote Authors

A **Quote Author Line** begins with the markup token `>>>`. If a quote author is specified the name of the quote author replaces the **Citation Author** in the `A1` field of the quote when written to the output file, and the last name of the [**Citation Author**](https://github.com/paralogismos/qris/wiki/Qris-Input-and-Output-Formats/_edit#citation-format) is written in the `A2` field of the quote, preceded by "in".

For example, if the [**Citation Author**](https://github.com/paralogismos/qris/wiki/Qris-Input-and-Output-Formats/_edit#citation-format) is "Smith, John Q." for a quote that specifies a quote author with `>>> Brown, Carol`, then the `A1` field will receive `Brown, Carol` and the `A2` field will receive `in Smith`.

One **Quote Author Line** may follow each quote.

## Quote Notes

A **Quote Note Line** ends with one of the markup tokens `jmr` or `jmr.` The body of a **Quote Note Line** is written to the `CY` field of the associated quote record in the output file.

One **Quote Note Line** may follow each quote.

## Supplementary Notes

A **Supplementary Note Line** ends with the markup token `%%`.

Multiple **Supplementary Note Lines** may follow each quote. Each supplementary note body is written to an individual `PB` field of the associated quote record in the output file.

## Keywords

A **Keyword Line** begins with one of the markup tokens `^s:` or `^S:`. A **Keyword Line** should contain one or more delimited keywords. The entire body of a **Keyword Line** is written to the `KW` field of the associated quote record in the output file.

**Keyword Lines** may occur in two places. One **Keyword Line** may follow each **Citation Line**, and one **Keyword Line** may follow each quote. If a **Keyword Line** follows a source citation and occurs before any quotes, the specified keywords will be associated with each individual quote for that source. If a **Keyword Line** follows a quote the specified keywords will be associated with only that quote. When a source has associated keywords and an individual quote from that source has its own keywords, the source keywords and quote keywords are concatenated and written to the `KW` field of the quote record.

## URLs

A **URL Line** begins with one of the markup tokens `https://` or `http://`. The content of a **URL Line** is written to the `UR` field of the associated quote record. Note that this field conflicts with the current file name field (also `UR`).

One **URL Line** may follow each quote.
