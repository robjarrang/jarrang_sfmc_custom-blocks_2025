# ESC email settings

One shared custom block for all ESC starter emails. Users choose **Brand**, **Footer logo**, **Footer style** and an optional **Campaign label**.

## Install once

1. Commit/push this repository through Tower. Pages continues to publish from the branch's `/docs` folder.
2. Register the new custom block endpoint in SFMC:
   `https://robjarrang.github.io/jarrang_sfmc_custom-blocks_2025/clients/esc/email-settings/modules/email-settings/`
3. Replace the contents of the existing **ESC_SNIP_Master_Setup** code snippet with `ESC_SNIP_Master_Setup.ampscript` from this folder. Keep its Customer Key **ESC_SNIP_Master_Setup**. The explicit footer choice takes precedence; emails without it retain the old category rules.
4. In each starter email, replace the old settings code snippet with **one Email settings custom block**, before the existing master-setup call. Keep the master-setup call once, outside the custom block:

   ```ampscript
   %%=ContentBlockByKey("ESC_SNIP_Master_Setup")=%%
   ```

5. Place the brand-dependent CSS after that call, before visible email content. `ESC-Email-Example.html` demonstrates the complete ordering using the email supplied for this task. `Brand-Dependent-Styles.html` is the exact trailing group of style blocks moved from its head, including the Outlook conditional styles. Move this group; do not add a duplicate copy. Keep the earlier static head styles in place.
6. Check a new email and a saved/reopened block in SFMC. The settings summary is editor-only. Subscriber Preview and a controlled send must resolve the actual branding. Confirm there is no summary or blank spacer in the sent email, and check the relocated CSS on the normal desktop/mobile, Outlook and dark-mode proofs.

The example is the supplied populated email with revised settings/CSS ordering, not a reconstruction of Content Builder's editable master-template regions. Apply the same change to the actual starter/master layout. The block must stay ahead of initialisation; the standard Block SDK cannot enforce its position or prevent someone inserting it twice. Include it once in each starter email and test the final result.

## Choices

- **Brand** selects the row in the existing `BrandSettings` Data Extension. All 31 supported keys are included, preserving the spelling of `C-Gen`. Council and Working Group choices are labelled accordingly. No brand records or API credentials are embedded.
- **Footer logo → Selected brand** uses the selected brand's footer logo and the existing URL/alternative-text defaults.
- **Footer logo → ESC** uses the main ESC footer logo, ESC homepage and ESC alternative text. Footer colours still follow the selected brand.
- **Footer style → Standard** keeps the original footer, including its subscriber-specific legal copy and links. This is the default.
- **Footer style → Industry** uses the supplied industry-partner copy and the Industry team mailbox for email updates and unsubscribe requests.
- **Footer style → Transactional** uses the supplied confirmation copy and three links for updating an email address, privacy and contacting ESC. The transactional variant keeps the footer logo and copyright.
- **Campaign label → ESC Industry Team** adds a top-right pill to the Decorative Header or an eyebrow above the title in Congress Lead Editorial and Congress Lead Poster. **None** is the default.

There is no automatic Data Extension synchronisation. To add confirmed brands, open **ESC / Email settings** in Studio, edit the **Brand** field, and add each display label and exact `BrandSettings.BrandKey` as a dropdown option. Values support letters, numbers, underscores and hyphens, up to 80 characters. Save the template and commit/push with Tower. Existing dropdown choices must be retained for saved emails. Both email suites use this same shared endpoint.

Changing a settings block does not execute AMPscript in the editing canvas or in Studio. Use SFMC Subscriber Preview to check the resulting full email. Missing brand records continue to produce the existing explicit setup error.

## Files and compatibility

- `projects/esc/email-settings.jarrang.json`: editable settings suite, including both PNG icons.
- `docs/clients/esc/email-settings/`: generated editor and catalogue.
- `ESC_SNIP_Master_Setup.ampscript`: updated setup source. Transport escaping in the supplied Markdown was removed; existing assignments, URLs and fallbacks were retained apart from the new footer-selection branch.
- `ESC-Email-Example.html`: revised supplied email example. Its existing module content is unchanged.
- `ESC_GLOBAL_Footer.html`: standalone SFMC footer with all three styles. Keep the Customer Key `ESC_GLOBAL_Footer`.
- `Brand-Dependent-Styles.html`: exact relocated CSS group for integration.

Existing emails without `@FooterLogoMode` retain their category-based footer rules. The master setup still handles legacy `@EmailType` header defaults. The Standard footer retains its existing subscriber-key branches and links.

No live SFMC assets are changed by downloading this package. Complete the installation and live checks above before client rollout.

## Brand labels (15 October 2026)

The Brand dropdown now uses descriptive names, alphabetically ordered within associations, councils and working groups, with ESC and ESC 365 first. Association abbreviations remain in brackets. Only display labels and ordering change; all supported SFMC values and defaults remain unchanged.

Names were checked against the [ESC communities directory](https://www.escardio.org/communities/), [councils](https://www.escardio.org/communities/councils/) and [working groups](https://www.escardio.org/communities/working-groups/). Rob confirmed the private BrandSettings mapping: `C-CS` is Basic Cardiovascular Science; `C-Gen` uses the generic ESC Councils banner. `C-CG` has no working brand and was explicitly removed on 15 October 2026. The dropdown now contains 31 choices. This is an authorised correction of an invalid option, including its saved publishing reference, not a general relaxation of Studio compatibility checks. If a previously saved block used `C-CG`, choose a supported brand before saving; the tool rejects that value rather than silently switching brands. All other stored brand values remain valid.

Publish the updated settings endpoint together with its project and rebuilt Studio. Existing browser drafts are not replaced automatically; reopen the latest repository. Reopen an existing SFMC settings block to see the new labels. No master setup or email HTML changes are required for this label update.

## CSS consolidation (5 November 2026)

The example's CSS was consolidated without changing any computed style: the two `max-width:640px` and two `max-width:580px` queries were merged, declarations repeated or overridden later were removed, and identical declaration sets were grouped. Only `display:none` elements differ, in their (unused) width. Replace the matching head blocks and the trailing group of the real master template with these versions; `Brand-Dependent-Styles.html` remains the exact trailing group.

- The former first `<style>` block (Congress lead and footer-logo mobile rules) now lives in the main responsive block, and the separate Congress `inline-table` query now sits in the trailing group's mobile query. Keep rule order within those queries: `.mobile-hide` comes after `.block`, so a hidden `.block` stays hidden.
- Removed selectors target classes that no ESC module, footer or example markup uses: `circles-field`, `swap-gap`, `news-card-feature`, `check-icon`, `esc-member-card(-wrap)`, `member-box`, `member-info`, `member-id-*`, `esc-lead-pad`, `letter-subhead`, `letter-signoff`, `deadline-card`, and two padding attribute selectors. If an older starter email still contains that markup, restore the rule. `esc-masthead-filled`, Outlook-generated `Mso*`/`ms-outlook-linkify` hooks and all client-specific hacks and Outlook conditional styles were kept.
- `.esc-btn:focus` and `.esc-btn-outline:focus` were removed because only anchors take focus and `a:focus` sets the same outline.
- Dark-mode fixes: solid buttons in Congress modules (Button row, Story, Personal letter) now keep their light button background, because `table.esc-btn td` outranks the later `.esc-button-row td` and similar section rules. Congress lead text falls back to white before the brand-colour rules, so if the brand colours are unavailable the lead is a dark card with white text rather than dark text.
- The link reset `a{color:inherit;…}` no longer uses `!important`. With it, the stylesheet beat every link's inline colour, so brand-coloured links (Read more, table of contents, link list, deadlines and others) showed in the surrounding grey text colour. Links without an inline colour still inherit; the Apple data-detector and Outlook hyperlink resets keep their `!important`.
- The dark-mode rules that use `%%=v(@PrimaryColour)=%%` need the master setup to have run first. Where this CSS sits in the `<head>` above the setup call, those declarations resolve to nothing in SFMC and Apple Mail shows the dark fallback instead of the brand-colour lead. Move the brand-dependent group below the setup call as step 5 above describes to get the brand colours in dark mode.
- Check the result in Subscriber Preview and the usual Outlook, mobile and dark-mode proofs before replacing the SFMC template.

## Button spacing and Outlook lines

The maintained modules and populated example now paint button cells as well as tables, reset table spacing, remove filled-button borders and keep total text/padding/border heights divisible by 4. Newsletter CTA Banner and Journal Section use table-based buttons in place of fractional `em` padding and percentage text-raise shims. Existing field IDs and tracking controls remain unchanged.

Update the live master/starter email's matching dark-mode rules from `Brand-Dependent-Styles.html`: filled buttons use `border:0 !important`; outline rules set `border-color:#ffffff !important` without replacing their border width. The example includes these same rule changes. Publish affected module pages, reopen/save existing blocks and run fresh Windows Outlook tests; browser checks cannot certify Word rendering.

## Shared typography

Apply the updated static responsive styles from `ESC-Email-Example.html` and the trailing `Brand-Dependent-Styles.html` group to the live starter/master email. Both contain changes for the shared type scale. The trailing group includes the 24px masthead and hero sizes on mobile and 12px footer text with a 16px line height.

Edit and save existing custom blocks in SFMC to regenerate their HTML with the new inline sizes. For the live `ESC_GLOBAL_Footer` Content Block, set its legal text and text links inline to 12px with a 16px exact line height for classic Windows Outlook. Run a controlled send before using the updated template for a campaign.

## Industry campaign label

**Campaign label → ESC Industry Team** is rendered by the header block itself. Use Decorative Header, Congress Lead Editorial or Congress Lead Poster. The Congress variants place it above the entered congress title. **None** is the default.

For an existing starter template, remove the earlier label section immediately before the main content slot. It starts with `%%[ IF @CampaignLabel == "INDUSTRY" THEN ]%%`, contains a table with the text “ESC Industry Team”, and ends with its matching `%%[ ENDIF ]%%`. Keep the settings, header and main content slot declarations. If the draft uses a separate HTML block for the old label, remove that block too.

Edit and save the header block to regenerate its HTML. The settings card in the **Default** canvas shows the chosen label. Check the masthead in **Preview and Test** with a subscriber selected.

## Select a footer style in SFMC

Replace the HTML of the existing **ESC_GLOBAL_Footer** Content Builder asset with `ESC_GLOBAL_Footer.html`. Keep the current Customer Key and the master template’s `ContentBlockByKey("ESC_GLOBAL_Footer")` reference. The updated settings block passes its choice as `@FooterStyle`. Emails without that setting use Standard.

Set **Footer style** on each email and check it with a subscriber selected in **Preview and Test**. **Footer logo** still controls the brand mark. For Industry, selecting the **ESC Industry Team** campaign label is a separate choice. For Transactional, configure the appropriate Transactional Send Classification in SFMC. The footer dropdown changes the rendered HTML; send classification controls which subscribers can receive the email.

## Update the footer social links

In **BrandSettings**, edit `FacebookURL`, `XURL`, `LinkedInURL`, `InstagramURL` or `YouTubeURL` on the relevant brand row. The master setup uses each populated value on the selected brand and looks up missing values on the `ESC` row. Update the `ESC` row for shared links. Replace the HTML of the existing `ESC_SNIP_Master_Setup` content asset with the updated AMPscript before expecting non-ESC rows to inherit those links. The Customer Key stays the same.

For the 29 November 2026 export, update `XURL` on the `ESC` row from `https://twitter.com/escabordo` to `https://x.com/escardio`. If `BrandKey` is the Data Extension primary key, import with **Update Only** and **Map by Header Row**. After updating the row and setup asset, test an ESC email and one with association-specific social links in **Preview and Test**.
