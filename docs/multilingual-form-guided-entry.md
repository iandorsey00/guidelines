# Level 2 Multilingual Form Discovery And Guided Entry

Use this procedure to prepare a translated working form and transfer reviewed answers into an official form. The workflow can run entirely on an iPhone using the browser, a translation tool, and a local document or Shortcut. The operator controls discovery, navigation, field entry, review, submission, and confirmation in the official form.

## 1. Determine The Highest Permitted Automation Level

1. Identify the exact form, official entry point, account type, and actions the operator needs to perform. Review the service's current terms of service, any form-specific rules, and the terms of any supported API or import that covers this form.
2. Determine which actions are permitted. Check access and capture, sharing form material with a translation service, local answer preparation and copying, automated navigation or field entry, and submission separately. Apply the [five levels of automation](automation-guidelines.md#five-levels-of-automation) to the permitted actions. Permission to prepare or enter information covers only that part of the workflow.
3. Record the highest level you can establish for the form and account, along with the policy links, relevant clauses, review date, and any unresolved questions. A service may permit different levels for different stages. Mark the ceiling **Unknown** when the available terms leave it unclear and seek clarification from the service when needed.

Use this procedure for stages where Level 2 is the highest feasible level. A higher level needs permission, a supported execution path, and adequate verification, recovery, and oversight. For manual-only stages, use direct entry. If the ceiling is unknown, continue only with actions whose permission you can establish, including a separate check before sharing any content with a translation service.

## Workflow Overview

![Multilingual form workflow from permissions through respondent verification and submission confirmation. New fields return the workflow to discovery.](images/multilingual-form-workflow.svg)

[简体中文流程图](images/multilingual-form-workflow.zh-CN.svg)

1. **Check permissions and roles.** Identify who can verify the answers and who can submit the form.
2. **Discover and translate.** Preserve the exact destination wording and assign stable field and choice IDs. Return to discovery when the destination reveals new fields.
3. **Prefill and share.** Add known answers, flag anything that needs confirmation, and send the working form privately to the respondent.
4. **Verify and complete.** The respondent confirms or corrects prefilled facts and supplies missing answers. Carry verified answers forward if a new stage requires a follow-up.
5. **Prepare destination answers.** Retain the original answers. Review needed translations and format each answer for the destination's language and controls.
6. **Transfer and review.** Use the highest feasible automation level. Use an authorized import or integration when available and verifiable. Use Guided Entry when Level 2 is the highest feasible level. Check what the destination received.
7. **Confirm submission.** The authorized person completes any required certification and checks the receipt or status.

## 2. Discover The Official Form

1. Record the source language, the respondent's preferred language, and the immediate goal. Use an authorized blank form or official field list when available.
2. Open the form yourself. Capture only the visible questions, field labels, instructions, choices, and required indicators needed for the current stage. On iPhone, copy selectable text or capture a cropped screenshot. Open menus manually to capture their choices. Remove existing answers, account details, session identifiers, and access links before sending material to a translation service.
3. Record the page or section, visible order, and surrounding context for repeated labels. For each field, note its control type, required status, exact source wording, options, and any visible format, unit, length, or attachment requirements. Record the choice or action that revealed a conditional field.
4. Mark unreadable details as **Needs review** and later stages you have not reached as **Unseen**. Proceed through sign-in, verification, consent, and certification yourself. Use the site's save or resume feature when available. When a later stage appears during normal use, capture the newly visible fields and extend the working definition.

## 3. Construct The Translated Form

- Keep one reusable blank definition. Store answers separately in private storage on the phone. The definition contains the form title, source and respondent languages, a revision, ordered stages, and ordered fields within each stage.
- Give each stage, field, and choice a stable ID. Assign IDs once and reuse them across translations, reorderings, and incremental discovery. Use the source label and context to match an existing field. If its meaning changes, review any affected answer before reusing it.
- Keep the exact source wording alongside the translated title, labels, instructions, and choices. Present the translated wording for collection and the source wording for matching the destination. Preserve distinctions such as required versus optional, one choice versus several, and dates or amounts with specific formats and units.
- Build the working form using controls suited to the source. Use text for names, phone numbers, and identifiers that can contain leading zeroes. Use dates, Boolean values, and single or multiple choice when applicable. Store selections by stable option ID and display the site's exact option text during transfer.
- Preserve original free-text answers and keep reviewed translations in separate values when the destination requires them. Check names, identifiers, dates, amounts, and legal wording against the source and the destination's required format. Leave unknown answers blank and ask the respondent to verify ambiguous material.

### Copy-Ready Translation Prompt

Replace the bracketed inputs, append the example under **Standard Definition Structure** as a format reference, and supply only form material cleared for sharing. Include the current blank definition when extending an existing form.

```text
Source language: [language or locale]
Respondent language: [language or locale]
Current stage and context: [page title and how it was reached]

Create a blank translated form definition from the supplied visible material.
Preserve the exact source labels, help text, and options alongside the translation.
Keep the observed stage, field, and option order. Record control types, required
status, formats, units, and observed conditions for visibility.

Reuse existing IDs for the same stages, fields, and options. Assign new IDs to
new items. Mark unclear wording or requirements as Needs review. Mark known
but unreached stages as Unseen. Leave all answers empty. Use the example only
as a format reference and build the definition from the supplied form material.
```

### Standard Definition Structure

Use the same fields in a readable worksheet or structured export. For a Shortcut, use UTF-8 JSON with the structure shown below. Omit optional text when absent. Set `requirement` to `required`, `optional`, or `unknown`. Use `unknown` for an unconfirmed field type. Set `status` to `needs_review` on an ambiguous stage, field, or option and `unseen` on a known, unreached stage. Keep stage, field, and option order in arrays. Record observed conditions as notes for the operator to check against the live form.

```json
{
  "version": 1,
  "form_id": "fictional-workshop",
  "revision": 1,
  "source_language": "en",
  "respondent_language": "zh-Hans",
  "source_title": "Workshop registration",
  "translated_title": "工作坊报名",
  "stages": [
    {
      "id": "S01",
      "source_label": "Attendance",
      "translated_label": "出席方式",
      "status": "observed",
      "fields": [
        {
          "id": "F01",
          "source_label": "Attendance format",
          "translated_label": "参加方式",
          "type": "single_choice",
          "requirement": "required",
          "options": [
            { "id": "online", "source_label": "Online", "translated_label": "线上参加" },
            { "id": "in_person", "source_label": "In person", "translated_label": "现场参加" }
          ]
        },
        {
          "id": "F02",
          "source_label": "Registration code",
          "translated_label": "报名编号",
          "type": "text",
          "requirement": "required"
        },
        {
          "id": "F03",
          "source_label": "Arrival date",
          "translated_label": "到达日期",
          "type": "date",
          "requirement": "required"
        }
      ]
    },
    {
      "id": "S02",
      "source_label": "Equipment",
      "translated_label": "设备",
      "status": "unseen",
      "condition_note": "The source indicates this stage follows an in-person selection.",
      "fields": []
    }
  ]
}
```

For observed instructions, hints, or format requirements, use paired `source_help` and `translated_help` strings on the relevant stage or field. Field types can include `text`, `textarea`, `date`, `boolean`, `single_choice`, `multi_choice`, `attachment`, `manual`, and `unknown`. Use `manual` for checkpoints that the operator completes in the official form.

## 4. Review, Collect, And Transfer

1. Compare the draft with the observed form. Check source text, order, required status, formats, exact choice wording, and translations. If using JSON, parse and validate it before rendering. Check supported version, valid field types and requirements, unique stage and field IDs, and unique choice IDs within each field. Flag unresolved or missing requirements before transfer.
2. Collect and save answers privately on the phone, indexed by field ID and bound to the form revision. Validate known required fields for the stage being completed. When new fields appear, save a new revision and carry forward only answers whose meaning and constraints still apply.
3. Show one reviewed answer at a time in destination order, with its exact source label and section context. A Shortcut may present a list and copy a value on request. For a choice, display the official wording for the operator to select. Keep progress as a local checklist or resume position based on the operator's confirmation in the destination.
4. Match each answer against the live field, then paste or select it manually. Pause if the official wording, options, or required fields changed. Review the destination, submit through its interface, and check its receipt or confirmation before recording completion. If the outcome is uncertain, check the site's status before submitting again.

Keep a selectable answer sheet available on the phone. A PDF can support printing or review. If you render HTML for PDF, escape inserted text and check the exported layout on the target device, including long labels, non-Latin text, and page breaks.

## Form Appearance And Interaction

Use the same information hierarchy and status wording across forms. Use native iPhone controls, system typography, and a single column that accommodates larger text. Let both languages wrap, give each control an accessible name, and make labels, values, and status changes readable with VoiceOver. Use text for status so it remains clear at any supported contrast setting or in grayscale.

| Element | Standard |
| --- | --- |
| Header | Show the form title, current section, and progress. Use **Answered** when collecting and **Entered** when transferring. Count the fields applicable to that stage. |
| Field labels | During collection, show the respondent's language first and the source label below it. During guided entry, show the exact destination label first and the translated label below it. Include section context when the same label occurs more than once. |
| Value | Show the value to enter on its own line beneath the labels. For a choice, show the exact option wording with a **Select** instruction. |
| Status | Use **Required** to identify a requirement, **Missing** for an unanswered required field, and **Needs review** for a value or mapping that needs checking. Keep the status next to its field. |
| Copy | Put **Copy** beside the text value it copies. Show and announce **Copied** when the copy succeeds. Offer Copy for reviewed values that are ready to transfer. |
| Progress and resume | Offer **Mark entered** after the operator checks the pasted value or selected option in the official form. Update the entered count on that confirmation. Save the current field and entered status locally so the operator can resume after switching apps or correct a mark. |

Use the guided-entry field order, labels, values, and durable status wording in the PDF. Keep values selectable and give long labels and translated text space to wrap. Print the same status text that appears in the interactive view.

### Worked Answer Sheet

The fictional workshop example below shows the section overview. In the interactive view, each field offers the action that applies to it. The PDF presents the labels, values, and durable statuses in the same order.

| Destination field | Translated label | Answer or status | iPhone action |
| --- | --- | --- | --- |
| Attendance format | 参加方式 | In person | Select **In person** in the official form, then choose **Mark entered**. |
| Registration code | 报名编号 | WK-0042 | **Copy** shows **Copied**. After checking the value in the official form, choose **Mark entered**. |
| Arrival date | 到达日期 | Required · Missing | Return to collection and enter the date. |

The header shows **Workshop registration · Attendance** with **0 of 3 entered**. It updates to **1 of 3 entered** when the operator confirms that the registration code appears correctly in the official form.

## Acceptance Check

Use a fictional form on an iPhone. Capture an initial stage, translate it, select an option that reveals a new field, save the revised definition, and resume without re-entering verified answers. Check the language order and layout at a larger text size and with VoiceOver. Verify that the worksheet flags missing required answers, displays exact destination choice text, and updates progress only when the operator confirms entry. If you include a PDF, compare its field order, wording, and statuses with the interactive sheet, then render the same saved inputs twice and compare the visible content and layout.

Related guidance is in [Automation Guidelines](automation-guidelines.md#five-levels-of-automation) and [Standards-First Development](standards-first.md).
