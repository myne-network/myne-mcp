# Connect an assistant to myne

myne is the hospitality CRM at [myne.network](https://myne.network). A cafe, or a venue on Lightspeed, Square, or me&u, connects an assistant here.

The guide is [docs.myne.network/mcp](https://docs.myne.network/mcp/).

The tool schema is public at [docs.myne.network/mcp/schema.json](https://docs.myne.network/mcp/schema.json). Read it before you connect. It lists each tool and its arguments. Calling a tool still needs a staff connection.

Connect an assistant to myne so it can look after the brand with you. It can create a brand, set up campaigns, automations, journeys, forms, Connection pages, and Objects, check the plan and invoices, and put tracking and website login on the brand site. A partner system that keeps its own records in sync uses the Brands API.

You approve access in myne, for one brand or several. The assistant then sees what you can do and which brands are on this connection. Name the brand you want. A brand created on this connection is added straight away. If you add or remove a brand another way, connect again so the assistant sees the new set.

Production: `https://mcp.myne.network/mcp`

Development: `https://mcp.dev.myne.network/mcp`

## Examples

### Bring quiet customers back

Look up the customers who have gone quiet, draft a campaign, and preview who would get it and what they would read. Sending the campaign stays a separate step in myne.

### Track a catering job or a piece of equipment

Set up Objects for the job, move them through stages, and add a workflow that runs when a record changes. The workflow stays off until someone turns it on.

### Reply to a customer

Open the conversation, draft the reply, and send it once the staff member confirms.

### See how a venue is doing

Check who is rostered, how labour spend compares with sales, and the reports for a venue or a promotion.

### Run a repeated admin job

Save an app on the records the brand already keeps, run it, and confirm the change with someone on the team.

### Check the plan and invoices

Read the current plan and payment health, then list the invoices. Changing the plan, opening checkout, or opening the billing portal waits until the person who manages billing agrees.

### Read the Xero profit and loss

When Xero is connected, read the profit and loss, balance sheet, and the other financial reports for a month, a quarter, or a financial year.

### Add tracking and sign-in to the brand site

Get the snippet for this brand, allow the website domains, and turn on website login after the staff member agrees. The live site uses the snippet. The assistant configures myne. It does not sign customers in.

### Put a signup form on the website

Open or create the form, copy the hosted link or website embed, and choose it as the website login signup form. Put the same form on a Connection page when people join from a QR code.

## Skills

### Session

See who is signed in and which brands this connection includes. Create a new brand for the signed-in person after they agree. That brand is added to this connection. See which features are on, and turn one on or off. Turning a feature on does not connect a POS or another outside app.

- `user_me`
- `brand_summary`
- `brand_create`
- `features_list`
- `features_enable`
- `features_disable`

### Customers

Find a customer, open their profile, and see what they have done. Add a customer, update their details, and link them to a business. A save happens straight away.

- `customers_list_recent`
- `customers_search`
- `customers_get`
- `customers_find`
- `customers_events`
- `customers_create`
- `customers_update`
- `customers_link_business`
- `customers_unlink_business`
- `customers_properties_list`
- `customers_properties_get`
- `customers_property_set`

### Businesses

Keep the companies you sell to or work with, and the contacts on those accounts. Set the Account Owner, the primary contact, and a role. Link a company email domain so mail from that domain lands on the right account. Business accounts need to be turned on for the brand.

- `businesses_list`
- `businesses_get`
- `businesses_create`
- `businesses_update`
- `businesses_set_contact_role`
- `businesses_set_primary_contact`
- `businesses_assign_owner`
- `businesses_enrich_website`
- `gmail_domain_mappings_list`
- `gmail_domain_mappings_get`
- `gmail_domain_mappings_upsert`
- `businesses_properties_get`
- `businesses_property_set`

### Custom properties

Add a field the brand wants on customers, businesses, or staff, such as a preference or a number. Set a value on one record. You can copy a field from a connected system onto that property.

- `custom_properties_list`
- `custom_properties_get`
- `custom_properties_create`
- `custom_properties_update`
- `custom_properties_materialise`
- `staff_properties_get`
- `staff_property_set`

### Products and groups

Look up locations, products, categories, product tags, and activities before you build a campaign or an offer. Add a tag to products, then find those products or limit sales by product to them. A tag is a type and a value, not a category. Create and update products and categories. The price is what the customer pays. When you stop selling a product, hide it. Past orders keep it. Create a manual Customer Group, then add or remove customers.

- `locations_list`
- `products_list`
- `product_tags_list`
- `product_tags_add`
- `products_get`
- `products_create`
- `products_update`
- `products_remove`
- `categories_list`
- `categories_get`
- `categories_create`
- `categories_update`
- `categories_remove`
- `activities_list`
- `groups_list`
- `groups_get`
- `groups_update`
- `groups_create`
- `groups_add_member`
- `groups_remove_member`

### Campaigns

See campaigns and how one performed. Draft a campaign for a Customer Group, including the email, and preview who would receive it and what they would read. A draft does not send.

- `campaigns_list`
- `campaigns_get`
- `campaigns_draft_upsert`
- `campaigns_email_get`
- `campaigns_email_create`
- `campaigns_email_update`
- `campaigns_preview_audience`
- `campaigns_preview_content`

### Automations

An automation runs when something happens, such as a visit or a reply. Read one, change an inactive one, and check recent runs. It stays off until someone confirms it should turn on.

- `automations_list`
- `automations_get`
- `automations_history`
- `automations_liquid_placeholders`
- `automations_liquid_validate`
- `automations_draft_upsert`
- `automations_enable`
- `automations_rerun`

### Journeys

A journey moves one customer or one Object record through stages. Create a journey, place someone on a stage, and update the fields on their card. Placing them on a stage happens straight away.

- `journeys_list`
- `journeys_get`
- `journeys_draft_upsert`
- `journeys_runs_list`
- `journeys_runs_upsert`
- `journeys_runs_remove`
- `journeys_property_map_get`
- `journeys_property_map_set`
- `journeys_run_fields_set`

### Inbox

Read recent conversations and open one thread. Draft a reply, preview it, and send it once the staff member confirms. The send goes out as a real message.

- `conversations_list_recent`
- `conversations_get`
- `messages_draft_upsert`
- `messages_preview`
- `messages_send`

### Signals

Signals covers the Signals Feed, pre-built Reports, and Custom Dashboards. Sales by product can be limited to products that share a tag. An AI Signal is a question with a run schedule. Its cards show on the Signals Feed. A Custom Dashboard is the page. A Custom Report is a tile on that page, and one can be saved to the home screen. A Report or a Custom Dashboard can be emailed once or on a schedule.

- `signals_dashboards_list`
- `signals_dashboards_get`
- `signals_dashboards_run`
- `signals_dashboards_create`
- `signals_dashboards_widget_create`
- `signals_dashboards_widget_update`
- `signals_dashboards_report_run`
- `signals_dashboards_report_home`
- `signals_feed_get`
- `signals_reports_search`
- `signals_reports_get`
- `signals_list`
- `signals_get`
- `signals_create`
- `signals_update`
- `signals_run`
- `signals_delete`
- `signals_feed_mark`
- `signals_feed_feedback`
- `signals_email_send`
- `signals_email_schedules_list`
- `signals_email_schedules_create`
- `signals_email_schedules_update`
- `signals_email_schedules_remove`

### Labour

Check the roster, labour spend, and how that spend compares with sales. Past weeks use approved timesheets. Upcoming weeks use the roster as the hours and spend budget, next to projected sales.

- `labour_vs_revenue`
- `timesheets_list`
- `roster_list`

### Payments

Check whether Stripe is connected for customer payments, list unpaid customer Subscription and Stripe invoices, send a hosted checkout or card-setup link, and charge a saved card on file after a staff member confirms. This is for customers paying the venue, not the brand's myne plan.

- `commerce_status`
- `commerce_checkout_create`
- `commerce_setup_checkout_create`
- `commerce_payment_methods_list`
- `commerce_charge_card`
- `commerce_payment_get`
- `commerce_invoices_list`
- `commerce_invoice_pay`

### Forms

A form is how someone joins or sends an enquiry. See the forms on this brand, change the questions, and copy the hosted link or website embed. Keep a form on one page, or split it into pages with follow-up questions and limits on what they can pick. Check which choices a question actually offers, including choices from a custom property and choices that change after an earlier answer. A submission always saves the customer. It can also create an Object record. Archive a form after the signed-in person agrees.

- `forms_list`
- `forms_get`
- `forms_option_targets`
- `forms_field_options`
- `forms_upsert`
- `forms_archive`

### Connection pages

A Connection page is the join screen someone opens from a QR code or a link. Set the form, promotions, content, and Subscriptions on that page, and choose whether they give their details first. Publish or archive the page after the signed-in person agrees.

- `connection_pages_list`
- `connection_pages_get`
- `connection_pages_upsert`
- `connection_pages_archive`
- `content_list`

### Images

Search the image library, upload a dropped file or public image URL, bring in photos from a website, and name images that have no name. Create or adjust an image, make a black or white version, or make a GIF. Reuse library URLs in Print Assets, campaigns, Connection pages, or products.

- `images_list`
- `images_discover_website`
- `images_import`
- `images_upload`
- `images_describe_status`
- `images_describe`
- `images_label`
- `images_create`
- `images_recolor`
- `images_gif`
- `images_jobs`

### Print assets

List QR codes and starter print templates, save named Print Assets designs using library images, logos, copy, and QRs, and generate 300 DPI PNG, JPG, or PDF files with optional 3 mm bleed.

- `qr_codes_list`
- `qr_codes_create`
- `print_assets_templates_list`
- `print_assets_list`
- `print_assets_get`
- `print_assets_upsert`
- `print_assets_remove`
- `print_assets_generate`

### Email templates

Open the brand's email templates and save a new one or a change. Use the email design in myne. Saving a template does not send it.

- `email_templates_list`
- `email_templates_get`
- `email_templates_create`
- `email_templates_update`

### Promotions

See Promotions and open one. Save a draft. The draft stays off until someone finishes it in myne.

- `promotions_list`
- `promotions_get`
- `promotions_draft_upsert`

### Subscriptions

A Subscription is a coffee club or other membership a customer pays the brand for. See the packages and who is paying. Save a draft of a package. A draft does not charge anyone. Plan is what the brand pays myne.

- `subscriptions_list`
- `subscriptions_get`
- `subscriptions_members`
- `subscriptions_draft_upsert`

### Loyalty

See a summary of the brand's loyalty programme.

- `loyalty_program_summary`

### Memberships

A membership lets a customer join a team and share part of what they earn, such as a club in a league. List the types and teams before you change them. The first team for a customer saves immediately. Moving them to another team asks for a confirmation.

- `memberships_list`
- `membership_types_create`
- `membership_types_update`
- `membership_types_archive`
- `membership_teams_create`
- `membership_teams_update`
- `membership_teams_archive`
- `membership_members_list`
- `membership_members_set`
- `membership_members_remove`

### Objects

Objects hold a batch, a catering job, or a piece of equipment. Create a type, add fields, and save records. You can also set up a question page that updates this record and creates the next one.

- `object_types_list`
- `object_fields_list`
- `object_relation_targets`
- `object_types_upsert`
- `object_fields_upsert`
- `object_schema_batch_upsert`
- `objects_list`
- `objects_get`
- `objects_upsert`
- `objects_batch_upsert`
- `objects_archive`
- `object_actions_list`
- `object_actions_save`
- `object_actions_run`
- `object_list_settings_upsert`
- `object_reports_search`
- `object_reports_get`

### Workflows

A workflow runs when a record is created or saved. Read one and save a change. It stays off until someone turns it on.

- `workflows_list`
- `workflows_get`
- `workflows_draft_upsert`

### Apps

An app is a repeated job on the records the brand already keeps. Read the apps, save a change, run it, and confirm before that change is kept.

- `apps_list`
- `apps_get`
- `apps_save`
- `apps_run`
- `apps_confirm`

### Webhooks

An inbound webhook lets another system push an event into myne, such as a form notification. List them, open one, and save the mapping. The save uses the mapping you send.

- `webhooks_list`
- `webhooks_get`
- `webhooks_update`

### Booking

See booking pages, the meetings booked on them, and the brand calendar. Update a page or a meeting type. Those saves apply straight away.

- `booking_pages_list`
- `bookings_list`
- `calendar_events_list`
- `booking_page_update`
- `booking_meeting_type_update`
- `booking_team_page_upsert`

### Website

Put the tracking snippet on the brand website, then turn on website login so returning customers can sign in. Get the snippets and examples for sign-in, a members page, and a welcome that uses their first name. Allow the site domains, choose the signup form, and turn login on after the signed-in person agrees. After the snippet is live, check that page views and sign-ins arrived.

- `website_install_get`
- `website_recipes_get`
- `website_client_api_get`
- `website_tracking_status`
- `website_write_key_create`
- `website_login_update`
- `website_write_key_regenerate`
- `website_catalogue_get`
- `website_catalogue_enable`
- `website_catalogue_publish`
- `website_catalogue_unpublish`

### Billing

See the plan and payment health for a brand, the plans that brand can choose, and its invoices. Plan is what the brand pays myne. Change the plan, open checkout, or open the billing portal when the signed-in person can manage billing. Checkout and the portal return a link for that person to finish.

- `billing_status`
- `billing_plans_list`
- `billing_invoices_list`
- `billing_invoice_get`
- `billing_change_plan`
- `billing_checkout`
- `billing_portal`

### Xero finance

When Xero is connected, read that organisation's financial reports: profit and loss, balance sheet, trial balance, executive summary, bank summary, budget summary, aged receivables, aged payables, and published tax reports. Month, quarter, and year follow the Xero period. These figures come from Xero. They are not the brand's myne plan, and they are not Subscription invoices.

- `xero_status`
- `xero_profit_and_loss`
- `xero_balance_sheet`
- `xero_trial_balance`
- `xero_executive_summary`
- `xero_bank_summary`
- `xero_budget_summary`
- `xero_aged_receivables`
- `xero_aged_payables`
- `xero_tax_reports`
