# Changelog

All notable changes to `qalainau/filament-warp-print` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.8.1] - 2026-12-27

### Security

- A Word or Excel template whose list of files would take too much memory is refused before it is opened.

## [1.8.0] - 2026-12-26

Run `php artisan filament:assets` after this update.

### Security

- A signed-in user who could edit or import print templates could get the address of another file on the same storage disk, or use it as the template's file. The fields now take only a file you upload or the file the template already has.
- Images read from a web address are now fetched uncompressed, and a compressed answer is refused, so the size limit holds.
- Some crafted Excel templates no longer keep the server busy.
- Word and Excel templates that would use too much memory are refused before they are read: more than 16 MB in one XML part, 32 MB of XML or 128 MB in total, or more elements, attributes and texts than fit in about 220 MB of memory. Templates in an encoding other than UTF-8 or UTF-16, or with a document type declaration, are refused too; Word, Excel, LibreOffice and Google write neither.
- Word and Excel templates that grow too much when they are filled in (a row with a lot in it, repeated for every line of a long list, for example) are refused before the rows are added: more than about 220 MB of memory in total, or more than 10,000 placeholders in one paragraph or cell. A list of 5,000 lines with 20 columns still prints.
- `Field::image()` in the rows of a JSON column no longer prints a file only because its path stands in the row.
- Image and photo elements of a designed template print only the values of `Field::image()` and images stored in the template, and the page that becomes the PDF loads embedded images only. An image element set to another kind of field prints nothing.
- A column with `->state()` now prints what `state()` returns in every row of a JSON column, heading and total rows included. Heading and total rows that your own `state()` puts into a table print as before.

### Changed

- **In the rows of a JSON column (a repeater saved to one column), `Field::image()` prints only files with a generated name**, as `FileUpload` gives them. This is also true inside `->directory()`. For files with other names, decide with `->state()`, which gets the row (see [Uploaded images, data URIs and files on your disk](README.md#uploaded-images-data-uris-and-files-on-your-disk)). Rows of a relation and rows from `->state()` print as before.
- If a template kept in code uses a field of another type in an image or photo element, for example a `Field::text()` that returns a data URI, change it to `Field::image()`.
- Image columns in the `->sample()` rows of a table are now read like the images of a record: a path on the image disk or a data URI.

## [1.7.0] - 2026-12-25

Run `php artisan filament:assets` after this update.

### Changed

- Filling in a form (panel page, link page and `forms()->save()`) now writes only the fields you changed since you opened it. Before, the last save put back every field, so it undid what a colleague had filled in meanwhile.
- If someone else changed the same field, it is not overwritten: the field shows their value in a message, your entry stays on the screen, the other fields are saved and the form is not submitted. Press *Save draft* or *Submit* again to replace it with yours. Automatic saving never replaces it. `forms()->save()` returns such a field with the code `conflict`.
- Deleting a filled form (or *Allow changes again*) removes its stored PDF only after the surrounding transaction is committed, so a rollback keeps the file.

### Fixed

- A document email that was sent is no longer reported as failed when writing its print log fails (which led to sending it twice). The error is reported to your exception handler.

## [1.6.1] - 2026-12-25

### Fixed

- **Send by email** in a table row is no longer offered for a record the user may not print (`canPrint()`, by default the policy's `view`). Before, sending was refused, but opening the window showed the subject, message and recipients filled with that record's values.

## [1.6.0] - 2026-12-25

Run `php artisan migrate` (a nullable column on `warp_print_entries`) and `php artisan filament:assets` after this update.

### Changed

- Submitting a form (and **Save to record**) writes back only the fields that differ from the record's value when the form was started. Before, every writable field was written, which put back values a colleague had changed in the meantime. The number of saved values in the message, and the result of `forms()->apply()`, now count only those fields. Forms started before this update, and apps that have not run the migration yet, work as before. To write every field again, start forms without the start values: `PrintEntry::creating(fn (PrintEntry $entry) => $entry->start_values = null)`.
- Publishing in the designer is refused with the same message as saving when someone else saved the draft after you opened it. Choose to load their version or to keep yours, then publish again. Code that calls `publishLayout()` on the page gets `['conflict' => true]` in that case.

### Fixed

- In the designer, publishing no longer overwrites a draft a colleague saved after you opened the template, and it stops when saving your own draft reported a conflict.
- In the designer, a colleague's save within the same second as yours is now noticed. Before, the later save overwrote it without a message.

## [1.5.1] - 2026-12-21

### Fixed

- In the designer, adding a column to a table with “Add column” no longer shows the error “Cannot read properties of undefined (reading 'length')”. The new column starts with an empty list of style rules, so “Add a rule” works on it right away.
- A PDF form now shows its page in the form designer and on the fill page in browsers that are a little older (for example Chrome before 140 or Safari 18). Before, the page stayed blank because the bundled pdf.js used JavaScript features only the newest browsers have; the plugin now ships the pdf.js build that adds them.

## [1.5.0] - 2026-12-11

### Added

- A title above a table: **Title above the table** in the designer (or `'title'` in a layout kept in code). It is printed above the heading row on every page the table continues on, can use `{{fields}}`, and never stays alone at the bottom of a page.
- `PrintSource::fileTitle($record, $template)` decides the name of a downloaded file per template, so a quote made from the invoices' source is no longer saved as “Invoice …”. By default it is `title($record)`, as before.
- `iframe[data-warp-print-frame]` and `[data-warp-print-page="2"]` find the preview and its pages in browser tests and screen recordings without relying on internal class names.

### Fixed

- The first preview in a browser could have a different number of pages from the next ones (for example 6 pages, then 5): rows were measured before the web font had loaded. The document is now laid out again once the font is ready.
- A table with a border could be measured wider than it is printed, so rows measured as one line came out on two (or the other way round).
- Total rows of your own (`__row` = `total`) now use the column's format for numbers (`$13,231.76` instead of `13231.76`), and text such as `'¥12,000'` in a money column is no longer dropped.
- `__row` and `__label` from a `Field::table()` reached the template only when they were added as columns.
- Two total rows in a row could be split over two pages. They now move to the next page together, with the row above them.
- Designer: on the *Last page* view, a table that continues after the items was drawn at its own place in the middle of the page instead of right under the items.
- Designer: the field list no longer shows the heading “Fields” twice. Fields without a group of their own are listed under “Other fields”.

## [1.4.1] - 2026-12-09

### Fixed

- Apps with several panels: each panel now uses only the sources given to its own `WarpPrintPlugin::make()->sources([...])`. Before, the sources of all panels were mixed, so *Document numbers* and the templates of another panel's sources showed up in a panel that did not register them. Templates, document numbers, issued documents and filled forms of another panel's sources are now hidden and cannot be opened there.

### Changed

- Spanish and Brazilian Portuguese: the designer's “Add up” option for a column now uses the usual words for a total carried to the next page (“suma y sigue”, “transporte”).
- Japanese and Korean: the designer's “Printed on / Printed at / Printed by” fields now read 印刷日・印刷日時・印刷した人 (인쇄일・인쇄 일시・인쇄한 사람) instead of the words for an issue date, so they are not mixed up with an invoice's own issue date.

## [1.4.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- German, French, Spanish, Italian and Brazilian Portuguese: messages with a number no longer read wrongly when the number is 1 (for example “1 Personen” instead of one person). The number now comes after the word, as in “Personen: 1”.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.3.0] - 2026-12-05

### Added

- PDF/A output for server-generated PDFs and password protection for emailed PDF attachments, with per-template settings and recipient passwords from the print source.
- Excel forms: an item can span two or more rows (a name row and a description row, with merged quantity and amount cells); the rows repeat together for every item, using the empty ruled rows first.
- Excel forms: image fields (`{{company.seal}}`, a product photo in an item row) are placed in their cell, fitted and centred. PNG, JPEG and GIF.
- A second table can continue after the flowing table (**Continue after the flowing table above**): payments after the items, starting where the items end and carrying on over pages with its own heading row, subtotal and carried total.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Smooth scrolling stops when the device asks for reduced motion, and focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

### Fixed

- Page subtotals and carried totals were measured as `0`, so a large total that wrapped onto two lines could push the last row of a page out of the table's area (it was cut off). They are now measured with the largest amount the table can show.

## [1.2.1] - 2026-12-03

### Fixed

- The `v1.2.0` tag pointed to an older commit, so `v1.2.0` did not contain the changes listed under 1.2.0 below. 1.2.1 has them (the code is the one described under 1.2.0; nothing else changed). If you installed 1.2.0, update to 1.2.1.

## [1.2.0] - 2026-12-03

### Added

- **Document numbers** (off by default): return `DocumentNumber::make(prefix: 'INV-{year}-', reset: 'fiscal-year', pad: 5)` from a source's new `documentNumber()` method and put `{{document_number}}` in the template. The number is given when the document is issued (print, PDF, Excel / Word, email, background job) — not in the preview — and the same record keeps its number when printed again. It counts per template (or shared `sequence`), per tenant and per period (`never`, `year`, `fiscal-year` with the start month of your choice, or `month`), and two prints at the same moment never get the same number. A new **Document numbers** page lists the numbers; **Void number** keeps a number as a gap with its reason, never to be given again. The number is also stored in the print log and used as the number of issued documents. Run `php artisan migrate`: the new migration adds two tables and a column to `warp_print_logs`. See [Document numbers](README.md#document-numbers).

## [1.1.1] - 2026-12-02

### Fixed

- Form link emails, public forms and submitted pages now use the linked record’s document language instead of the sender’s screen language; mail customization can still override the email locale.

## [1.1.0] - 2026-12-01

### Added

- CSP nonce support — inline scripts get `nonce` when the app uses `Vite::useCspNonce()`; print previews load the published `warp-print.js` instead of inline scripts under a nonce, so run `php artisan filament:assets` after updating. Without a nonce the HTML is unchanged.

### Fixed

- Public form links (filled in without logging in) no longer fail with a 500 when the template's source model is scoped to a Warp SaaS tenant: the page and its saves now run inside the tenant that sent the link.

## [1.0.5] - 2026-11-28

### Fixed

- **Text is easier to read when the panel color is a light one (Amber, Yellow, Lime, Green…)**: links, the field list and buttons on hover, the file drop area, the table mark, and on the form filling page the main button, the image buttons (white text) and the links used the panel's primary-600, which reads at only 2.6–3.2:1 with those colors. Text now uses primary-700 (primary-800 on a light primary background) and the white-text buttons use a primary-700 background, so every Filament color reads at 4.5:1 or more. In dark mode the form filling page now uses primary-400 for its links and buttons (with dark text on the buttons); its links were 3.4:1 with Blue. Icons and outlines are unchanged.

## [1.0.4] - 2026-11-27

### Fixed

- **Starter “納品書” (Japanese delivery note): the phone number was cut off under a long company name**: the company name and “TEL …” shared one small box, so a company name that wrapped onto a second line pushed the phone number out of the box. The name now has its own line and shrinks to fit, with the phone number below it. The starter envelope's company name also shrinks to fit now. Templates you already created from these starters keep their layout: move the boxes in the designer, or create the template again from the starter.

## [1.0.3] - 2026-11-22

### Fixed

- Starting a form entry or sending a form link now also asks your policy's `create` for form entries; the buttons are hidden and the calls refused for someone your policy does not allow to create one.

## [1.0.2] - 2026-11-20

### Fixed

- Filling in a PDF or paper form: an amount typed with thousands separators (`50,000`) or in full-width digits no longer stops *Submit* with "Please write a number" (the server already accepted it).
- Submitting a form with a missing signature or other required fields now scrolls to the list of what is missing, so it can be read next to the red frames.
- Designer: a table added from the left side fits inside the page margins instead of running off the right edge, and money columns start wider than quantity columns, so amounts stay on one line.

### Changed

- The print window first selects a template in the document's language (the record's `documentLocale()`, or the screen language for several records). Templates without a *Document language* match any language. Templates passed in a fixed order (`->templates([...])`) keep that order.
- Filling in *As a list*: the field name comes first, and under it a small picture of where the field is on the form, marked in yellow with a short caption, instead of a red frame above the name.

## [1.0.1] - 2026-11-20

### Fixed

- **Console error `warpPrint is not defined`**: on pages where Livewire re-renders a Print component inside another Alpine component, the browser console could show `warpPrint is not defined` before the component's script had arrived. An empty component is now registered up front, and the real one replaces it as soon as it loads. No visible change.

## [1.0.0] - 2026-11-20

### Added

- `PrintSource` and `Field` (text, number, money, date, datetime, boolean, image, table): the fields a template may use, with computed values, relations followed by dots and eager loaded, and dates as wall-clock text in the panel's timezone.
- `WarpPrintPlugin` with the Print templates resource: designed layouts, label sheets, Excel or Word files and PDF or paper forms, per tenant, with duplicates of shared templates.
- The designer: text, fields, item tables, images, lines, boxes, barcodes and QR codes in millimetres; rulers, grid, snapping with guides, alignment and spacing, undo and redo, copy and paste, keyboard nudging; the first, next and last page views; a draft saved as you go, publishing with notes, earlier versions, warnings when someone else saved, and a preview that is the printed page.
- One renderer for the designer, the print window and server PDFs. Item tables continue over pages with the heading repeated, totals carried forward and brought forward, page subtotals, empty ruled rows, a fixed number of rows per page and a shorter last page above the totals; elements on chosen pages, under the last row, or only when a field matches.
- Heading rows for groups of items: a table adds a row across it wherever a chosen item field changes (one heading per delivery on a monthly invoice), never leaves a heading alone at the bottom of a page, and counts only items in row numbers and totals.
- `php artisan warp-print:check-pdf`: makes one PDF with the configured driver and reports the time, the pages, the embedded fonts (and whether Japanese, Chinese or Korean text has a font), or the cause of a failure with a hint.
- `PrintsOnlyApproved::approvalRequired()`: records that need no approval print without one.
- `PrintSource::currency()`: money fields without a currency of their own are shown in each record's currency (£, $, ¥ …) in the designer, the print window, PDFs, Excel forms and email text.
- Formats: numbers, money in the currency's own decimals, dates with patterns including Japanese eras, yes/no, capitals; `{{field|format}}` in text; page numbers.
- `PrintAction` and `PrintBulkAction`: a print window with the preview and page count, the browser's print dialog, PDF and Excel downloads; labels with used labels skipped and copies of each.
- `PrintTableAction`: the table as it is filtered, searched and sorted, printed as a list.
- Server PDFs with Browsershot or Gotenberg (`WarpPrint::pdf()`), and `WarpPrint::xlsx()` / `WarpPrint::html()`.
- Excel forms: `{{fields}}` in the user's own .xlsx, item rows filled into ruled rows and then added, with merged cells, formulas, conditional formats, data validation, page breaks, images and the print area following.
- The print log, with a reprint mark from the second print of a record.
- Translations in English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean, and simplified and traditional Chinese.
- Multi-tenancy: `PrintSource::scopedQuery()` reads only the current tenant's records (printing, designer samples, Excel), following the panel's ownership relationship (`BelongsTo`, `MorphTo` or many-to-many), with `$isScopedToTenant` and `$tenantOwnershipRelationshipName` on the source. `canManageTemplates()` receives the `$tenant`.
- Remote images are off by default: `WarpPrintPlugin::remoteImages()` / `remote_images.allow` allow every host, a list of hosts (`*.example.org`) or a closure per tenant and user. Allowed images are downloaded by Warp Print — internal addresses refused, the checked address pinned, redirects checked again, size, time and image type limited — and embedded as data, so the PDF engine gets no URLs. The designer has an image URL box that says why a URL cannot be used, and does not save a template with a refused image URL; when printing, a refused image is left empty.
- `Field::image()->directory()`: keep image paths inside one folder (one per tenant).
- Browsershot's Chrome may only look up the font stylesheet hosts and `pdf.browsershot.allow_hosts`.
- Starter templates (**From a starter**): Japanese invoice, quote, delivery note and receipt; English invoice, quote and receipt; address labels, price tags, a postcard and a Naga 3 envelope. Their fields are matched to the source by path, common names and type, or by `PrintSource::starterFields()`, and the fields that were not found are reported. `WarpPrint::fromStarter()`.
- `EmailPrintAction` and `EmailPrintBulkAction`: send the PDF (or the Excel file) by email, with the recipients from `PrintSource::mailRecipients()` and a subject and message with fields set per template; the bulk action sends each record to its own recipients in the background. `->modifyMailUsing()`, `WarpPrint::send()`, `mail.mailer`. Emails are logged with their recipients.
- Copies (original and copy, up to five per record, `{{copy.label}}`) and watermarks shown always, on reprints, from the second copy, on test prints of the draft or when a field matches.
- Calculated fields: formulas over the fields (arithmetic, `round`, `sum(items.amount)`, `if`, `addDays`, `endOfMonth`, `concat`, …), per document or per item row, read by a small parser that runs no code; the result for the sample is shown while typing.
- Conditional styles on elements and table columns (colour, background, bold when a field matches), and *greater than*, *at least*, *less than*, *at most* and *contains* for conditions.
- Text blocks with headings, bold, italic, underline and lists, continuing onto added pages when they are long.
- Postal code boxes for Japanese postcards and envelopes, kanji numerals and upright letters for vertical addresses, Naga 4 and Kaku 2 envelope sizes, and red name and date stamps.
- Large batches in the background: above `batch_limit` the print window offers one PDF (split into parts in a ZIP when long), one PDF per record or Excel files; a queued job makes them as the user who asked (panel, tenant, language) and sends a Filament notification with a signed download for that user. `WarpPrint::queue()`, `exports.*` config, `PrintExport` pruned after `exports.keep_hours`.
- Issued documents (`archive.enabled`, per template *Keep the issued PDFs*): every server PDF is kept unchanged with its SHA-256 hash and the date, amount and counterparty from `PrintSource::archiveMeta()`; the **Issued documents** page searches, downloads and checks them, the print window downloads the issued PDF again, and the same data is not stored twice. `WarpPrintPlugin::canViewArchive()`, `->archive()`, `archive.keep_years`.
- Export and import of templates as JSON (with Excel files inside), from the templates page and with `php artisan warp-print:export` / `warp-print:import`.
- Warp Flow approvals: `Field::approval()` (status, applicant, approvers and dates of the latest round) and the `PrintsOnlyApproved` source trait.
- Word documents: the *Excel or Word file* kind also takes a `.docx`. `{{fields}}` anywhere in the text, tables, header and footer are replaced (also when Word saved a field in pieces), a table row with item fields is repeated for every item (`{{items.#}}` numbers the rows), values of several lines become lines, and the settings page lists the fields found and where. Download from the print window (**Download Word**; a ZIP for several records), email attachments, background exports and `WarpPrint::docx()`; PDF through the Gotenberg driver (`GotenbergDriver::officeToPdf()`).
- `WarpPrint::office()` fills an Excel or a Word template, whichever the template holds.
- Charts: a *Chart* element draws bars, a line or a pie from the rows of a table of the source — up to four values side by side, a title with `{{fields}}`, values written like their column (money, numbers), a legend, round axis steps. Vector shapes from the same renderer in the designer, the print window and server PDFs.
- Starter templates: purchase order (発注書), statement of account (取引明細書), payslip (給与明細書) and a 100 × 150 mm shipping label (送り状), each in Japanese and English. Their fields are matched to common names of purchasing, ledger and payroll data (`vendor.name`, `deliver_by`, `previous_balance`, `net_pay`, …), and only to fields of a fitting type.
- Subtotals for groups of items: with a heading field chosen, *Subtotal under each group* adds a row under each group with the totals of the *Add up* columns and a text that may use `{{fields}}`; the subtotal never moves to the next page without the item above it, and is left out of row numbers, page subtotals and carried totals. In layouts kept in code: `group.subtotal`. A source can also put heading and total rows of its own among the rows (`__row`, `__label`).
- `PrintTableAction::totals()` and `PrintTableAction::groupBy()`: a Total row at the end of a printed list, formatted by the column, and a heading (and Subtotal) for each group — by a column, a field of the record, the table's `Sum` summarizers or the group chosen on screen.
- Labels for item rows: a label template can print one label for each row of a table (*One label for → Each row of Items*) and as many labels as a number field says (*Labels of each*; quantity 3 gives 3 labels, 0 none). The row's columns become fields of the label (`{{items.name}}`), `{{label.number}} / {{label.count}}` prints 1 / 3, the print window shows the number of labels, and one print stops at 5,000 labels and says so. In layouts kept in code: `labels.each` and `labels.copiesField`.
- The designer reports a table column placed outside a table (where it prints nothing) as a field that cannot be used.
- Barcodes: Code 128, EAN-13 / JAN, GS1-128 (application identifiers in brackets, FNC1 added), UPC-A, Code 39, ITF / ITF-14, NW-7 (Codabar), DataMatrix (ECC 200, 10 × 10 to 48 × 48) and the Japan Post customer barcode. The designer says under *Type* what each value must look like and warns while the sample value does not fit; the number under the bars shows the added check digit. Each type is read back with a decoder in the tests, on screen and in the server PDF.
- PDF and paper forms (template type *PDF or paper form*): upload a PDF or scans of a paper form, read its fillable (AcroForm) fields, or let *Find boxes on this page* suggest fields on a scan; fields for text, numbers, amounts, dates (also split into era / year / month / day boxes), one character per box, check boxes, choices that are circled or ticked, lists, signatures, photos, seals, calculated values and item rows that continue on an extra sheet. `FillFormAction` fills a form in on the page (or as a list on phones) with the record's values, saves drafts, checks required fields and formats in the browser and on the server, and saves writable fields back to the record (`Field::writable()`). `SendFormLinkAction` emails a link that people without an account can fill in and sign; the page gets only the values the form uses, it expires and closes once submitted, and the result is saved to the record after review. *Filled forms* lists every entry with Download PDF, Save to record, Allow changes again and Send a new link; `FormEntrySubmitted` is dispatched. Values are written on the original page with pdf-lib, the same code in the browser and in Node.js 18+ on the server (no Chrome): `WarpPrint::pdf()`, emails and background exports work for forms. `php artisan warp-print:fonts` installs Noto Sans / Serif JP for embedding, `php artisan warp-print:check-forms` checks the server.
- Document language: `PrintSource::documentLocale(Model $record)` and `WarpPrintPlugin::documentLocale()` (a code or a closure receiving `$record` and `$source`) choose the language of a document separately from the screen. While a record is rendered, the app, Carbon and `Number` locales switch to it and are put back afterwards (also on errors): `state()` values, number, money and date formats, translations, email subject and message, archived PDFs, Excel and PDF forms. Previews, PDFs, background exports and bulk emails use each record's own language.
- `WarpPrint::syncTemplate()` creates and publishes a template kept in code, and publishes a new version only when the layout changed (element IDs are ignored).
- `WarpPrint::syncTemplate(..., shared: true)` keeps the template shared by all tenants, also when called inside a tenant's panel. `tenant:` together with `shared: true` throws.
- Photos over several pages: a *Photos* element lays out the photos of a table's rows (an image column and a caption with `{{fields}}`) in a grid of 1–6 across with a fixed photo height, and the photos that do not fit continue on added pages after the item table. Rows without a photo are skipped, no photos print nothing, page numbers count the added pages, and *Last page* elements move to the last photo page. At most 200 photos and 50 added pages per record. The same in the designer, the print window and server PDFs.
- `DocumentEmailed` event after each email sent — from `EmailPrintAction`, `WarpPrint::send()` and once per email in background batches — with the template, record, `to`, `cc`, the user and the attachment kind. Use it to note on the record that the document was sent.
- **Document language** for each template (`locale` on `warp_print_templates`; a *Document language* field in the template's settings; "Match the screen or the customer" by default, or one of the 10 languages). Month and weekday names (`MMM`, `MMMM`, `ddd`, `dddd`) and AM / PM in dates are then always in that language, on the page, in Excel and Word cells and in email. Templates made from a starter get the starter's language, and the language is exported and imported with the template.
- Text sections in templates: `{{#name}}…{{/name}}` is shown only when `name` is not empty (null, empty or only spaces hides it), and what is inside can use `{{name}}` as usual. Use it in a photo caption to leave out the separator when there is no caption: `{{#}}{{#caption}}. {{caption}}{{/caption}}`. `{{#}}` (the number) is unchanged, a section can contain one more section, and a section that is never closed is printed as written. Works the same in the preview, print window, PDFs and in e-mail subjects and bodies.
- `canAccessUsing()` and `canWriteUsing()` on `WarpPrintPlugin` for the template designer and filling in. The lists of templates, entries and issued documents ask your app's policy (`viewAny`) when you have one; the designer and filled forms check `view` and `update` (read only without `update`), and printing checks the policy with the signed-in user.
