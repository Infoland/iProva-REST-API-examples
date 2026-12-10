# Changelog

This page defines all the changes that were done in the API. There is a difference between the version of the API and the version of Zenya. A new major API version will only be created when we have to introduce breaking changes to the API. New routes, enhanced routes and bug fixes can be introduced with a new Zenya version without creating a new API version.

- [Pre 7.0.0 changes](Documentation/ChangeLogs/Pre%20700.md)
- [Breaking changes](Documentation/ChangeLogs/BreakingChanges.md)

## Changes in Zenya 7.9.0.3
Change|Route|Remarks
|--|--|--|
Added | **POST** cases/{case_id}/case_attachments | Adds an attachment to the case itself. Upload the file first with POST cases/attachments or cases/attachments/stream.
Added | **POST** cases/{case_id}/case_hyperlinks | Adds a hyperlink to the case itself
Added | **POST** cases/{case_id}/notes | Adds a note to the case itself
Added | **GET** cases/{case_id}/related_cases | Gets every case related to a case, in one list: its parent or preceding case, its sub, follow-up and split-off cases, the cases merged into it, and the cases it references (with the references of the cases merged into it) 
Added | **GET** cases/case_attachments | Gets the attachments of cases, newest first. A case's list also contains the attachments of the cases merged into it. The file itself comes via the download routes.
Added | **GET** cases/case_hyperlinks | Gets the hyperlinks of cases, newest first. A case's list also contains the hyperlinks of the cases merged into it.
Added | **DELETE** cases/referenced_cases/{referenced_case_id} | Delete a reference. It is removed from both cases.
Added | **GET** cases/settings | Gets the Flow settings
Added | **GET** documents/document_styles | Get the styles of modern documents: one per type, ordered by type
Added | **PATCH** documents/document_styles/{type} | Change a document style. The change applies immediately to every modern document, published ones included.
Added | **POST** users/me/application_state | Stores a value for a key of the current user; creates the key, or replaces the value when the key already exists
Added | **DELETE** users/me/application_state | Removes the given keys of the current user; keys without a stored value are skipped
Changed | **GET** objects/{object_id}/scheduled_tasks | Added parameters sort_direction, sort_on
Changed | **GET** users | Added parameter $filter
Changed | **GET** users/me/application_state | Added parameter application_state_keys
Changed | **GET** app_registrations | Removed parameter is_public_system_app_registration
Changed | **GET** users/me/application_state | Removed parameter application_state_key
Removed | **GET** cases/attachments |
Removed | **GET** cases/hyperlinks |
Removed | **PUT** users/me/application_state |
<!-- Changed | **GET** users | Added response code 400 -->
<!-- Changed | **POST** users/filter | Added response code 400 -->
<!-- Changed | **GET** users/filter/{filter_id} | Added response code 400 -->
<!-- Changed | **GET** users/me/application_state | Removed response code 404 -->

## Changes in Zenya 7.9.0.2
Change|Route|Remarks
|--|--|--|
Added | **POST** url_tokens | Issues a url token for a relative GET url. Passing the token as `?url_token=` on exactly that url authenticates the request as the current user, repeatedly, until it expires. The route's own authorization still applies.
Added | **GET** cases/{case_id}/question_lists | Get the completed question lists linked to this case
Added | **GET** cases/{case_id}/referenced_cases | Get the references of a case, newest first. A reference shows on both cases, each side with its own referenced_case_id. The list also contains the references of the cases merged into the case.
Added | **GET** cases/{case_id}/scheduled_tasks | Get the i+Schedule task the case was created from
Added | **GET** cases/{case_id}/state_change_requests/{state_change_request_id} | Get the status of a state change request
Added | **GET** cases/attachments | Gets the attachments of cases, newest first. A case's list also contains the attachments of the cases merged into it. The file itself comes via the download routes.
Added | **GET** cases/case_types/{case_type_id}/state_forms | Get the state forms of a case type
Added | **GET** cases/case_types/{case_type_id}/state_forms/{state_form_id} | Get a state form of a case type
Added | **GET** cases/case_types/{case_type_id}/transitions | Get the transitions of a case type
Added | **GET**, **PATCH** cases/case_types/{case_type_id}/transitions/{transition_id} |
Added | **GET** cases/classification_schemes/{classification_scheme_id} | Get a classification scheme
Added | **GET** cases/correspondences | Gets the correspondences of cases, newest first. A case's list also contains the correspondences of the cases merged into it. Meetings are left out; they have their own route.
Added | **GET** cases/correspondences/{correspondence_id} | Gets a correspondence of a case
Added | **GET** cases/correspondences/{correspondence_id}/attachments/{attachment_id}/download | Downloads an attachment of a correspondence
Added | **GET** cases/hyperlinks | Gets the hyperlinks of cases, newest first. A case's list also contains the hyperlinks of the cases merged into it.
Added | **GET** cases/meetings | Gets the meetings of cases, newest first. A case's list also contains the meetings of the cases merged into it.
Added | **GET** cases/meetings/{meeting_id} | Gets a meeting of a case
Added | **GET** cases/meetings/{meeting_id}/attachments/{attachment_id}/download | Downloads an attachment of a meeting
Added | **GET** cases/notes | Gets the notes of cases, newest first. A case's list also contains the notes of the cases merged into it.
Added | **GET** cases/to_dos | Gets the to-dos of cases, ordered by to_do_id
Added | **GET** documents/{document_id}/document_type/writing_instructions | Get the writing instructions of the document type of a document's published version
Added | **PATCH** documents/{document_id}/v{version_number}/contents | Apply JSON Patch operations to the content of a draft modern document version
Added | **GET** documents/{document_id}/v{version_number}/document_type/writing_instructions | Get the writing instructions of the document type of a specific document version
Added | **GET**, **POST** documents/document_types/{document_type_id}/writing_instructions |
Added | **DELETE**, **GET**, **PATCH** documents/document_types/{document_type_id}/writing_instructions/{writing_instruction_id} |
Changed | **GET** organization_units | Added parameter include_admins
Changed | **GET** organization_units/{organization_unit_id} | Added parameters include_admins, include_usage
Changed | **GET** app_registrations | Added parameter is_public_system_app_registration
Changed | **GET** cases | Added parameters include_co_owners, include_others_involved, include_similarity, parent_case_ids, parent_relation_types, roles, similar_to_case_id, sort_direction, sort_on
Changed | **GET** cases/{case_id} | Added parameters include_analysis, include_co_owners, include_completed_what_to_do_actions, include_export_dates, include_others_involved, include_state_history
Changed | **GET** cases/case_types/{case_type_id} | Added parameter include_section_permissions
Changed | **GET** cases/case_types/{case_type_id}/permissions | Added parameter include_preferred
Changed | **GET** cases/to_dos/{to_do_id} | Added parameters include_descriptions, include_resolved_actors, include_titles. Removed parameters include_description_translations, include_resolved_actor_users, include_title_translations
Changed | **GET** cases/case_types/{case_type_id}/states | Added parameters include_descriptions, include_titles, include_what_to_do_definition
<!-- Changed | **DELETE** risks/{risk_id}/actions/{action_id} | Added response code 400 -->
<!-- Changed | **DELETE** risks/controls/{control_id}/actions/{action_id} | Added response code 400 -->
<!-- Changed | **DELETE** risks/controls/{control_id}/custom_control_test_questions/{custom_control_test_question_id} | Added response code 400 -->
<!-- Changed | **GET** cases | Added response code 403 -->

## Changes in Zenya 7.9.0
Change|Route|Remarks
|--|--|--|
Added | **POST** cases/{case_id}/field_prompt_requests | 
Added | **GET** cases/{case_id}/field_prompt_requests/{field_prompt_request_id} | 
Added | **GET** documents/{document_id}/contents/pages/{page_number} | Get a single page of the published process document
Added | **GET** documents/{document_id}/contents/pages/{page_number}/download | Download the SVG for a page of the published process document
Added | **GET** documents/{document_id}/contents/pages/{pagenumber}/process_shapes | Get process shapes for a specific page of the published document version
Added | **GET** documents/{document_id}/contents/process_shapes | Get all process shapes for the published document version
Added | **GET** documents/{document_id}/contents/process_shapes/{process_shape_id} | Get a specific process shape by id for the published document version
Added | **GET** documents/{document_id}/v{version_number}/contents/pages/{page_number}/download | Download the SVG for a page of the requested version of the process document
Added | **GET** documents/{document_id}/v{version_number}/contents/pages/{pagenumber}/process_shapes | Get process shapes for a specific page of the document version
Added | **GET** documents/{document_id}/v{version_number}/contents/process_shapes | Get all process shapes for the document version
Added | **GET** documents/{document_id}/v{version_number}/contents/process_shapes/{process_shape_id} | Get a specific process shape by id for the document version
Added | **GET** documents/document_types/{document_type_id}/matrix_roles | Gets matrix roles for a document type
Added | **GET** documents/document_types/{document_type_id}/matrix_roles/{matrix_role_id}/image/download | Downloads the image for a matrix role
Added | **GET** documents/process_shape_definitions | Get all process shape definitions
Added | **GET** documents/process_shape_definitions/{process_shape_definition_id} | Get a specific process shape definition
Added | **GET** documents/process_shape_definitions/{process_shape_definition_id}/images/{image_type}/download | Download a process shape definition image
Added | **POST** oauth/authorize/login | Validates user credentials against a registered public OAuth client and returns a short-lived authorization code. The code is intended to be immediately exchanged for tokens via POST /oauth/token; it is not a token itself.
Added | **POST** oauth/revoke | Revokes a refresh token or an access token, as described by RFC 7009. Revocation is idempotent: an unknown, expired or already revoked token is accepted as well, so the endpoint cannot be used to probe which tokens exist.
Added | **PATCH** risks/score_sections/{score_section_id} | Updates a score section
Added | **POST** saml2 | Post a SAML login attempt
Added | **PUT** settings/allow_disabling_captcha | Allow/disallow survey study administrators and case type managers to turn the CAPTCHA off for individual survey studies and mobile forms
Changed | **GET** bearer_tokens/saml2/data | Added parameters client_id, code_challenge, redirect_uri
Changed | **GET** cases/subject_trees/{subject_tree_id}/subjects | Added parameter include_deactivated
Changed | **POST** oauth/token | Property 'code' added to RequestBody for schema 'application/x-www-form-urlencoded' ()
Changed | **POST** oauth/token | Property 'redirect_uri' added to RequestBody for schema 'application/x-www-form-urlencoded' ()
Changed | **POST** oauth/token | Property 'code_verifier' added to RequestBody for schema 'application/x-www-form-urlencoded' ()
Changed | **POST** oauth/token | Property 'set_cookie' added to RequestBody for schema 'application/x-www-form-urlencoded' ()
Changed | **POST** oauth/token | Property 'persistent_cookie' added to RequestBody for schema 'application/x-www-form-urlencoded' ()
Changed | **POST** oauth/token | Property 'refresh_token' added to RequestBody for schema 'application/x-www-form-urlencoded' ()
Changed | **GET** organization_units | Added parameter include_users
Changed | **GET** organization_units/{organization_unit_id} | Added parameter include_users
Changed | **GET** organization_units/filter/{filter_id} | Added parameters include_managers, include_users
Changed | **GET** saml/saml2 | Added parameters client_id, code_challenge, redirect_uri
Changed | **GET** users | Added parameters email_addresses, manager_ids, position_ids
Changed | **GET** users | Removed parameters managers_ids, positions_ids
Removed | **POST** cases/{caseId}/field_prompt_requests | Removed
Removed | **GET** cases/{caseId}/field_prompt_requests/{field_prompt_request_id} | Removed
Removed | **PATCH** risks/score_sections/{scoreSectionId} | Removed
<!-- Changed | **POST** documents/{document_id}/v{version}/email | Added response code 204 -->
<!-- Changed | **POST** documents/{document_id}/v{version}/email | Added response code 400 -->
<!-- Changed | **POST** documents/{document_id}/v{version}/email | Added response code 403 -->
<!-- Changed | **POST** documents/{document_id}/v{version}/email | Added response code 404 -->
<!-- Changed | **POST** documents/{document_id}/v{version}/email | Added response code 429 -->
<!-- Changed | **GET** app_registrations | Removed response code 403 -->
<!-- Changed | **GET** app_registrations/{app_registration_id} | Removed response code 403 -->
<!-- Changed | **POST** event | Removed response code 200 -->

## Changes in Zenya 7.8.0 Update 10
Change|Route|Remarks
|--|--|--|
Added | **GET** documents/{document_id}/document_type/contents | Get the default contents stored on the document type of a document's published version, which a new
document of that type starts with
Added | **GET** documents/{document_id}/v{version_number}/document_type/contents | Get the default contents stored on the document type of a specific document version, which a new
document of that type starts with
Changed | **GET** documents/{document_id}/v{version_number}/contents | Added parameter revision
Changed | **PUT** documents/{document_id}/v{version_number}/contents | Added parameter revision
Changed | **GET** documents/{document_id}/v{version}/media_items/{document_media_id}/download | Added parameter revision
<!-- Changed | **GET** documents/{document_id}/v{version_number}/contents | Added response code 400 -->

## Changes in Zenya 7.8.0 Update 9
Change|Route|Remarks
|--|--|--|
Added | **GET** agents/conversations/{conversation_id} | Gets a single conversation. Its state names the case the conversation created; the case
itself (draft or sent, its fields) is read from the cases API.
Added | oData-style filtering on `list_item_id` and `name` from a list custom field | See [filtering documentation](Documentation/Filtering.md)
Changed | **GET** cases/{case_id}/case_forms/{case_form_id} | Added parameter include_fields
Changed | **GET** objects | Added `attention_required` member to the dto and oData-style filtering.
Changed | **GET** objects | Added `qr_code/code` oData-style filtering.
Changed | **GET** objects | Added `statistics/number_of_open_cases`, `statistics/number_of_open_scheduled_tasks` and `statistics/number_of_open_corrective_actions` members to the dto and oData-style filtering
Changed | **GET** objects/data_types | Added parameters include_lookup_definitions
Changed | **GET** objects/data_types/{data_type_id} | Added parameter include_lookup_definition

## Changes in Zenya 7.8.0 Update 8
Change|Route|Remarks
|--|--|--|
Changed | **GET** agents/conversations | Added parameter conversation_ids

## Changes in Zenya 7.8.0 Update 7
Change|Route|Remarks
|--|--|--|
Added | oData style filtering on email_address, formatted_text and checkbox custom field types | See [filtering documentation](Documentation/Filtering.md)
Added | oData-style filtering on `organization_unit_id` and `name` from an organization unit custom field | See [filtering documentation](Documentation/Filtering.md)
Added | oData-style filtering on `user_id` and `user_name` from an user custom field | See [filtering documentation](Documentation/Filtering.md)
Added | oData-style filtering on `attachment_id` and `file_name` from an attachments custom field | See [filtering documentation](Documentation/Filtering.md)
Added | oData-style filtering on `hyperlink_id` and `description` from a hyperlinks custom field | See [filtering documentation](Documentation/Filtering.md)
Added | oData-style filtering on `object_id` and `display_name` from a data type custom field | See [filtering documentation](Documentation/Filtering.md)
Added | oData-style filtering on `position_id` and `position_name` from a position custom field | See [filtering documentation](Documentation/Filtering.md)
Added | **PATCH** agents/conversations/{conversation_id} | Updates a conversation. Only the owner may rename it; auto-generated titles are not
special-cased, so a manual title can itself be renamed again.
Added | **GET**, **PUT** documents/document_types/{document_type_id}/contents | Gets or puts the default content of a modern structured document type


## Changes in Zenya 7.8.0 Update 6
Change|Route|Remarks
|--|--|--|
Added | oData style filtering on date and date times | See [filtering documentation](Documentation/Filtering.md)
Changed | **GET** objects | Added $filter querystring parameter, for oData styled filtering. Added `last_modified_date_time` member to the dto. Added `last_modified_date_time` as valid value for `sort_on` querystring parameter,
Added | **GET** documents/{document_id}/media_items | Gets the metadata of all media items linked to the current (published) document version
Added | **GET** documents/{document_id}/media_items/{document_media_id} | Gets the metadata of a media item linked to the current (published) document version
Added | **GET** documents/{document_id}/v{version}/media_items | Gets the metadata of all media items linked to a specific document version
Added | **GET** documents/{document_id}/v{version}/media_items/{document_media_id} | Gets the metadata of a media item linked to a specific document version
Added | **GET** documents/{media_item_id}/versions | Gets all versions of a media item, ordered by version number descending
Added | **GET** documents/{media_item_id}/versions/{media_item_version_id} | Gets a specific version of a media itemB
Added | **GET** documents/media_folders/{media_folder_id}/media_items | Gets a paged list of media items in a media folder
Added | **GET** documents/media_items/{media_item_id} | Gets a single media item, with its current version's metadata
<!-- Changed | **GET** agents | Added parameter include_open_feedback_count
Changed | **GET** agents/{agent_id} | Added parameter include_open_feedback_count
Added | **GET**, **POST** agents/conversation_feedback |
Added | **DELETE**, **GET**, **PATCH** agents/conversation_feedback/{conversation_feedback_id} |
Added | **GET** agents/conversations | Gets all conversations ordered by last activity
Added | **DELETE** agents/conversations/{conversation_id} | Deletes a specific conversation by ID
Added | **GET** agents/conversations/{conversation_id}/messages | Gets the messages for the given conversation -->

## Changes in Zenya 7.8.0 Update 5
Change|Route|Remarks
|--|--|--|
Added | **GET** custom_fields | Get a paged list of custom fields (across all modules).
Changed | **GET** documents/{document_id}/v{version_number}/contents | Added parameter legacy_mode
Changed | **PUT** documents/{document_id}/v{version_number}/contents | Added parameter legacy_mode
Added | **POST** documents/media_folders/{media_folder_id}/media_items | Creates a media item from an already-uploaded attachment
Added | **POST** documents/media_items/{media_item_id}/versions | Creates a new version of an existing media item from an already-uploaded attachment


## Changes in Zenya 7.8.0
Change|Route|Remarks
|--|--|--|
Added | **GET** .well-known/jwks.json | Returns the JSON Web Key Set (JWKS) for the current tenant
Added | **GET** .well-known/openid-configuration | Returns the OpenID Connect discovery document for the current tenant
Changed | **GET** audits/{audit_id}/findings | Added parameters include_actions, include_linked_entities
Changed | **GET** compliance/compliance_cells/{framework_item_id}/{organization_unit_id}/findings | Added parameters include_actions, include_linked_entities
Changed | **GET** compliance/compliance_cells/{framework_item_id}/{organization_unit_id}/findings/{finding_id} | Added parameters include_actions, include_linked_entities
Added | **POST** compliance/compliance_cells/{framework_item_id}/{organization_unit_id}/findings/{finding_id}/actions | Creates a new action for the given compliance cell finding
Added | **DELETE** compliance/compliance_cells/{framework_item_id}/{organization_unit_id}/findings/{finding_id}/actions/{action_id} | Removes an action from the given compliance cell finding
Added | **GET** compliance/compliance_cells/{framework_item_id}/{organization_unit_id}/findings/{finding_id}/attachments/{attachment_id}/download | Downloads an attachment for a compliance cell finding
Added | **POST** compliance/compliance_cells/{framework_item_id}/{organization_unit_id}/findings/{finding_id}/comments | Create a new comment for a finding
Added | **GET**, **PATCH** compliance/settings | Gets or updates compliance settings
Added | **GET**, **POST** favorite_groups | Gets or adds favorite groups
Added | **DELETE**, **PATCH** favorite_groups/{favorite_group_id} | Deletes or updates a favorite group
Changed | **GET** favorites | Added parameter include_groups
Changed | **GET** findings | Added parameters framework_item_ids, include_actions, include_linked_entities, organization_unit_ids
Added | **POST** findings/{finding_id}/linked_entities | Adds a linked entity to a finding
Added | **DELETE** findings/{finding_id}/linked_entities/{linked_entity_id} | Removes a linked entity from a finding
Changed | **GET** objects/data_types/{data_type_id} | Added parameter include_cases_configuration
Changed | **GET** user_groups/{user_group_id} | Added parameter include_jit_eligible_members
Changed | **GET** users/me/favorites | Added parameter include_groups
Added | **GET**, **POST** users/me/jit_activations | Gets or adds JIT activations for a user
Added | **GET**, **PATCH** users/me/jit_activations/{jit_activation_id} | Gets or updates a specific JIT activation for a user
Added | **GET** users/me/jit_eligible_user_groups | Gets user groups for which the current user is eligible for JIT access
Changed | **GET** audits/{audit_id}/findings | Removed parameter includeActions
Changed | **GET** findings | Removed parameter includeActions


## Changes in Zenya 7.7.0 Update 7

Change|Route|Remarks
|--|--|--|
Added | **POST** risks/{risk_id}/attachments | Copies an attachment for a risk custom field, creating a temporary attachment
Added | **POST** risks/controls/{control_id}/attachments | Copies an attachment for a control custom field, creating a temporary attachment

## Changes in Zenya 7.7.0 Update 6

Change|Route|Remarks
|--|--|--|
Changed | **PATCH** / **DELETE** cases/{case_id} | Added parameter case_secret
Changed | **PUT** cases/{case_id}/fields | Added parameter case_secret
Changed | **PUT** cases/{case_id}/fields/{field_id} | Added parameter case_secret
Changed | **PUT** cases/{case_id}/fields/{field_name} | Added parameter case_secret
Added | **PUT** settings/enabled_ai_search_results | Enable/disable AI Search and Browse modes
Added | **PUT** settings/enabled_ai_search_results_in_compliance | Enable/disable AI Evidence Suggestion in Compliance
Added | **PUT** settings/enabled_ai_search_results_with_answers | Enable/disable AI answers in search results
Removed | **PUT** settings/enabled_ai_evidence_scout | Replaced by **PUT** settings/enabled_ai_search_results_in_compliance.

## Changes in Zenya 7.7.0 Update 5

Change|Route|Remarks
|--|--|--|
Changed | **GET** users/me/tasks | Added parameter include_total
Changed | **GET** documents/folders/{folder_id} | Removed parameter is_delegate_user

## Changes in Zenya 7.7.0 Update 4

Change|Route|Remarks
|--|--|--|
Added | **GET** risks/{risk_id}/attachments/{attachment_id}/download | Downloads an attachment for a risk custom field
Added | **GET** risks/controls/{control_id}/attachments/{attachment_id}/download | Downloads an attachment for a control custom field
Changed | **GET** users | Added parameter login_codes
Changed | **GET** users | Deprecated parameter login_code

## Changes in Zenya 7.7.0 Update 3

Change|Route|Remarks
|--|--|--|
Added | **PATCH** objects/custom_fields/{field_id} | Updates a custom field

## Changes in Zenya 7.7.0 Update 2

Change|Route|Remarks
|--|--|--|
Changed | **GET** cases/case_types/{case_type_id}/fields | Added parameter is_system_field
Changed | **GET** cases/fields | Added parameter is_system_field
Added | **PUT** settings/enabled_ai_compare_previous_changes_documents | Set whether AI Compare Previous Changes is enabled or disabled for the environment
Removed | **GET** documents/{document_id}/searchtext | Removed route

## Changes in Zenya 7.7.0

Change|Route|Remarks
|--|--|--|
Changed | **GET** audits | Added parameters include_custom_fields and include_custom_field_ids
Changed | **GET** audits/{audit_id} | Added parameters include_custom_fields and include_custom_field_ids
Added | **POST** audits/{audit_id}/custom_fields | Sets the valiue of the given custom fields for an audit
Added | **GET**, **POST** audits/custom_fields | Custom field support for audits
Added | **PATCH**, **DELETE** audits/custom_fields/{field_id} | Updates or deletes an audit custom field
Added | **GET** audits/custom_fields/{field_id}/list_items | Gets the list items for an audit custom field which has list items
Added | **POST** campaigns/{campaign_id}/timeline_events/ generate_image_requests | Generates an image request for a timeline event
Added | **GET** campaigns/{campaign_id}/timeline_events/ generate_image_requests/{image_generation_request_id} | Gets a specific image generation request
Added | **POST** campaigns/{campaign_id}/timeline_events/ image_generation_prompt_suggestion_requests | Create a prompt suggestion request for generating an optimized image generation prompt
Added | **GET** campaigns/{campaign_id}/timeline_events/ image_generation_prompt_suggestion_requests/{prompt_suggestion_request_id} | Get a specific prompt suggestion request
Added | **POST** campaigns/timeline_events/ image_generation_requests/{image_generation_request_id}/feedback | Submit feedback for AI-generated image in a timeline
Changed | **GET** cases | Added parameter include_field_ids
Changed | **GET** cases/{case_id} | Added parameter include_field_ids
Added | **GET** cases/fields/{field_id}/list_items | Get the list items for a specific field that has list items
Added | **GET** compliance/dashboarding_wake_up | Wake up iccube
Changed | **GET** documents | Added parameters include_check_info, include_read_roles, include_writer_invitations
Added | **POST** documents/{document_id}/v{version}/generate_comparison_requests | Generate a comparison request for the specified document version
Added | **GET** documents/{document_id}/v{version}/ generate_comparison_requests/{document_comparison_generation_request_id} | Get a specific comparison generation request
Added | **POST** documents/{document_id}/v{version}/generate_summary_requests | Generate a summary request for the specified document version
Added | **GET** documents/{document_id}/v{version}/ generate_summary_requests/{document_summary_generation_request_id} | Get a specific generation generation request
Added | **GET** documents/custom_fields | Get a list of custom fields for document versions
Added | **GET** documents/custom_fields/{field_id}/list_items | Get the list items for a specific field that has list items
Changed | **PATCH** finding_classifications/{finding_classification_id} | Updates a finding classification
Changed | **GET** hyperlinks | Added parameter hyperlink_ids
Changed | **GET** objects/{object_id}/cases | Added parameters include_fields, include_field_ids
Changed | **GET** objects/{object_id}/documents | Added parameter include_check_info, include_read_roles, include_writer_invitations, include_custom_fields, include_custom_field_ids
Changed | **GET** objects/{object_id}/objects | Added parameters include_custom_fields, include_custom_field_ids
Changed | **GET** objects/{object_id}/scheduled_tasks | Added parameter include_attachments
Changed | **GET** objects/{object_id}/schedules | Added parameters include_hyperlinks, include_permissions, include_planning, include_recurrence_pattern
Changed | **GET** objects/custom_fields | Added parameter include_list_items
Changed | **GET** objects/data_types | Added parameter usage_allowed_in
Changed | **GET** organization_units | Added parameter include_managers
Changed | **GET** organization_units/{organization_unit_id} | Added parameter include_managers
Changed | **GET** positions | Added parameters offset, limit, envelope, include_total
Changed | **GET** positions/filter/{filter_id} | Added parameters offset, limit, envelope, include_total
Added | **POST** question_lists/filter/{filter_id}/generate_analysis_requests | Start generation of analysis for question lists matching the filter
Added | **GET** question_lists/filter/{filter_id}/generate_analysis_requests/{request_id} | Gets the status of a question list generation request
Added | **POST** question_lists/filter/{filter_id}/generate_analysis_requests/{request_id}/feedback | Submit feedback for AI-generated summary of question lists
Added | **GET**, **POST** risks/consequence_categories | Consequence category support for risks
Added | **PATCH**, **DELETE** risks/consequence_categories/{consequence_category_id} | Updates or deleted a consequence category
Added | **GET** risks/control_test_schedule_occurrences | Gets control test schedule occurrences
Changed | **GET** risks/custom_fields | Added parameter field_ids, include_list_items 
Added | **POST** risks/custom_fields | Creates a new risk field
Added | **GET**, **POST** risks/custom_fields/{field_id} | Custom fields support for risks
Added | **POST** risks/risk_categories | Create a new risk category
Added | **PATCH**, **DELETE** risks/risk_categories/{risk_category_id} | Updates or deletes a risk category
Added | **POST** risks/risk_matrices | Creates a new risk matrix
Added | **PATCH**, **DELETE** risks/risk_matrices/{risk_matrix_id} | Updates or deletes a risk matrix
Added | **POST** risks/score_sections | Creates a new score section
Added | **PATCH**, **DELETE** risks/score_sections/{score_section_id} | Updates or deletes a score section
Added | **PUT** settings/enabled_ai_analyze_findings_audit | Enable/disable AI analysis of audit findings
Added | **PUT** settings/enabled_ai_evidence_scout | Enable/disable Evidence Scout integration
Added | **PUT** settings/enabled_ai_execute_flow_open_prompt | Enable/disable AI open prompt excecution for Flow
Added | **PUT** settings/enabled_ai_summary_check | Enable/disable AI summary for question lists
Added | **PUT** settings/enabled_ai_summary_documents | Enable/disable AI summary for documents
Added | **PUT** settings/enabled_ai_translate_documents | Enable/disable AI translation of interactive documents
Added | **PUT** settings/enabled_timeline_event_ai_image | Enable/disable AI image generation for timeline events
Changed | **GET** users | Added parameter external_ids, managers_id, positions_ids, organization_unit_ids, is_manager
Changed | **PATCH** finding_classifications/finding_classification_id | Moved to `finding_classifications/{finding_classification_id}`
Changed | **ANY** consequence_categories | Moved to risks/consequence_categories
Changed | **POST** audits/{audit_id}/attachments/copy | Moved to `audits/{audit_id}/attachments`
Removed | **ANY** user_groups/properties | Removed route(s)
Removed | **ANY** user_groups/properties/{property_name} | Removed route(s)
Removed | **ANY** users/properties | Removed route(s)
Removed | **ANY** users/properties/{property_name} | Removed route(s)

## Changes in Zenya 7.6.0 Update 7

Change|Route|Remarks
|--|--|--|
Changed | **GET** portals/{portal_id}/content_items | Added parameter include_permissions
Changed | **GET** portals/content_items | Added parameter include_content_chunks
Changed | **GET** portals/content_items | Added parameter include_permissions
Added | **ANY** settings/show_ip_in_activity_log | Exposed setting about showing  the IP address column in the activity log
Added | **ANY** settings/show_user_in_activity_log | Exposed setting about showing the username column int the activity log

## Changes in Zenya 7.6.0 Update 6

Change|Route|Remarks
|--|--|--|
Added | **ANY** cases/{caseId}/field_prompt_requests | Create a request to execute a prompt on a part of case and get the result
Added | **ANY** compliance/compliance_cells/{framework_item_id}/{organization_unit_id}/evidence_suggestions |
Changed | **GET** compliance/framework_item_configurations | Added parameter include_owners (Indicates that you want the owners)
Changed | **GET** compliance/framework_item_configurations/{framework_item_id} | Added parameter include_owners (Indicates that you want the owners)

## Changes in Zenya 7.6.0 Update 5

Change|Route|Remarks
|--|--|--|
Added | **POST** question_lists/filter | Stores a filter to be used to get question lists in a follow up call
Added | **GET** question_lists/filter/{filter_id} | Retrieve question lists using a previously defined filter

## Changes in Zenya 7.6.0 Update 3

Change|Route|Remarks
|--|--|--|
Changed | **PATCH** compliance/views/{view_id} | Added PATCH operation (Updates a view)
Added | **ANY** settings/show_linked_risks_in_my_control_tests | Added a setting indicating whether to show linked risks in "My control tests"

## Changes in Zenya 7.6.0 Update 1

The default api version has changed from 4 to 5. Since all breaking changes between these versions were in the users or user_groups api's, which have been removed in 7.6, we can safely change the default api version now.

## Changes in Zenya 7.6.0

Change|Route|Remarks
|--|--|--|
Added | **ANY** compliance/views | For compliance (in beta)
Changed | **GET** documents | Added GET operation
Added | **ANY** objects/{object_id}/change_proposals | Added new change proposal system to cards
Changed | **GET** objects/{object_id}/documents | Added parameter include_involved_persons
Changed | **GET** objects/data_types and objects/data_types/{data_type_id} | Added parameters include_list_definitions and include_import_field
Changed | **GET** objects/{object_id}/question_lists | Removed parameter include_final_verdict (because this is always returned)
Added | **GET** question_lists  and  question_lists/{question_list_id}| Added GET operation
Added | **GET** question_lists/survey_studies | Added GET operation
Changed | **GET** question_lists/survey_studies/{survey_study_id} | Added parameters include_subjects and include_actors and removed parameter include_question_list
Added | **GET** audits/{audit_id}/findings/{finding_id}/attachments/{attachment_id}/download | Download an attachment from a finding of an audit
Removed | **GET** audits/findings/{finding_id}/attachments/{attachment_id}/download | Removed this route to download an attachment from a finding of an audit


## Changes in Zenya 7.5.0 Update 9

Change|Route|Remarks
|--|--|--|
Changed | **POST** organization_units/filter | The returned object now includes a new property: 'ParentIds'
Changed | **GET** organization_units | Added parameter 'parent_ids' (parent ids to filter on)

## Changes in Zenya 7.5.0 Update 3

Change|Route|Remarks
|--|--|--|
Added | **POST** audits/{audit_id}/attachments/copy | Copy the attachment of an audit, to use in a different audit
Changed | **GET** audits | Added parameter 'archived' (filter on archived audits)

## Changes in Zenya 7.5.0 Update 1

Change|Route|Remarks
|--|--|--|
Added | **ANY** app_registrations | API to manage the app registrations
Added | **ANY** audits/dashboarding_wake_up | Wakes up the dashboarding for audits
Added | **ANY** oauth/token | Token for the app registrations
Changed | **GET** organization_units | Added parameter active (filters on active/inactive organization units)
Changed | **PATCH** organization_units/{organization_unit_id} | Property 'active' added
Changed | **POST** organization_units/filter | Property 'external_ids' added, property 'active' added

## Changes in Zenya 7.5.0

Change|Route|Remarks
|--|--|--|
Deleted | **ANY** data | These were the beta routes for the new implementation of the `card file` module. 
Added | **ANY** objects | These are routes for the new implementation of the `card file` module. NB: image_base64 property is still in beta
Deprecated | **ANY** card_files | These are routes for the old implementation of the `card file` module.
Changed | **GET** card_files/cards/{card_id} | Removed parameter include_archived
Changed | **PUT** cases/case_types/{case_type_id}/permissions | Added PUT operation
Added | **ANY** question_lists/question_list_templates | Get question list templates
Added | **ANY** question_lists/question_list_templates/{question_list_template_id} | Get a question list template
Changed | **GET** risks | Added parameter object_ids (Get only risks which have these cards) and removed parameter card_ids
Changed | **POST** risks/control_templates | Properties 'control_test_data_type_ids', 'use_manual_field_order' and 'manual_field_order' added
Changed | **PATCH** risks/control_templates/{control_template_id} | Properties 'control_test_data_type_ids', 'use_manual_field_order', 'manual_field_order' and 'clear_consequence_categories' added
Changed | **GET** risks/control_tests | Added parameter object_ids (Get only control tests which have these cards) and removed parameter card_ids
Changed | **GET** risks/controls | Added parameter object_ids (Get only controls which have these cards) and removed parameter card_ids
Changed | **POST** risks/controls/{control_id}/control_tests | Property 'object_id' added 
Changed | **GET** risks/controls/{control_id}/control_tests | Added parameter object_ids (Get only control tests which have these cards)
Changed | **POST** risks/controls/filter | Property 'object_ids' added
Changed | **POST** risks/filter | Property 'object_ids' added
Changed | **POST** risks/risk_templates | limit_allowed_frameworks can now be null
Changed | **GET** organization_units | Removed parameter mode and legacy_mode
Changed | **GET** organization_units/{organization_unit_id} | Removed parameter legacy_mode
Changed | **GET** organization_units/filter/{filter_id} | Removed parameter legacy_mode

## Changes in Zenya 7.4.0 Update 6

Change|Route|Remarks
|--|--|--|
Changed | **GET** campaigns/dashboarding_wake_up | The return type was changed from DateTime to DashboardingWakeUpGetDto 
Changed | **GET** documents/dashboarding_wake_up | The return type was changed from DateTime to DashboardingWakeUpGetDto
Changed | **GET** organization_units | Added a new string parameter called _external_ids_ to filter on external ids

## Changes in Zenya 7.4.0 Update 5

Change|Route|Remarks
|--|--|--|
Changed | **PATCH** documents/{document_id}/v{version} | Added the boolean property 'locked'. This can lock or unlock the document
Changed | **GET** documents/{document_id}/v{version} | Added the boolean parameter 'include_lock_info'. This will return whether the document is locked. If this is the case, it returns an object with lock information
Added | **GET** healthprobe/dashboarding | Returns "ok" to confirm dashboarding is up and running
Changed | **GET** risks/dashboarding_wake_up | Returns an object of type DashboardingWakeUpDto instead of DateTime
Added | **GET** organization_levels | Gets all organization levels
Added | **GET** organization_levels/{organization_level_id} | Gets an organization level

## Changes in Zenya 7.4.0 Update 4

Change|Route|Remarks
|--|--|--|
Added | **PATCH** organization_units/{organization_unit_id} | Updates an organization unit
Added | **DELETE** organization_units/{organization_unit_id} | Deletes an organization unit
Changed | **GET** search | Added the following parameters: _searchScope_ (of type SearchScopeDto?), _collectionId_ (of type int?) and _continuationToken_ (of type string?)

## Changes in Zenya 7.4.0 Update 3

Change|Route|Remarks
|--|--|--|
Added | **POST** organization_units | Creates a new organization unit

## Changes in Zenya 7.4.0 Update 2

Change|Route|Remarks
|--|--|--|
Changed | **GET** risks/controls/filter/{filter_id} | Added the _include_control_test_reviews_ parameter: includes the control test reviews for the control tests when include_latest_control_tests is true
Changed | **GET** risks/controls | Added the _include_control_test_reviews_ parameter: includes the control test reviews for the control tests when include_latest_control_tests is true
Changed | **GET** risks/controls/{control_id} | Added the _include_control_test_reviews_ parameter: includes the control test reviews for the control tests when include_latest_control_tests is true


## Changes in Zenya 7.4.0 Update 1

Change|Route|Remarks
|--|--|--|
Changed | **GET** organization_units/{organization_unit_id} | Added the _legacy_mode_ flag: if set to false, it will return the new dto format
Changed | **GET** organization_units | Added the _legacy_mode_ flag: if set to false, it will return the new dto format
Changed | **GET** organization_units/filter/{filter_id} | Added the _legacy_mode_ flag: if set to false, it will return the new dto format
Added | **POST** cases/{case_id:int}/correspondences | Adds new correspondence
Added | **POST** cases/{case_id:int}/meetings | Adds new meeting

## Changes in Zenya 7.4.0.0

Change|Route|Remarks
|--|--|--|
Added | **ANY** audits and sub routes | Added API for audits
Added | **ANY** findings and sub routes| Added API for findings
Added | **ANY** finding_classifications and sub routes | Added API for finding classification
Changed | **GET** hyperlinks | **Breaking change** Get a list of hyperlinks has been reimplemented to be faster and give more meta data
Changed | **GET** risks | Added filter parameters main_risk_ids, added extension include_sub_risk_actions
Changed | **POST** risks | Added property 'is_main_risk'
Changed | **PATCH** risks/{risk_id} | Property 'overridden_main_risk_properties' added
Added | **ANY** risks/{risk_id}/issues | Added issue management
Changed | **ANY** risks/risk_templates | Added support for framework limitations on the risk templates
Changed | **ANY** risks/control_templates | Added support for framework limitations on the control templates
Changed | **ANY** risks/control_templates | Added support for actions on control tests and control test reviews on the control templates
Added | **ANY** risks/control_tests/{control_test_id}/actions | Manage actions on tests
Added | **ANY** risks/control_test_reviews/{control_test_review_id}/actions | Manage actions on reviews
Changed | **GET** risks/control_tests | Added parameter include_actions, include_reviews and card_ids
Changed | **ANY** risks/controls/{control_id}/control_tests | Added support for hyperlinks on tests
Changed | **POST** risks/controls/{control_id}/issues  | Added support for hyperlinks on issues
Changed | **GET** risks/controls/filter/{filter_id} | Added include_custom_fields and include_custom_field_ids parameters to also include all or specific custom fields 
Changed | **POST** risks/filter | Property 'main_risk_ids' added
Added | **ANY** zenya_url_tokens | Added route to create tokens which can validate if the call was really done by your Zenya
Deleted | **ANY** card_files/sections | **Breaking change** section management was never used from the api
Deleted | **ANY** card_files/{card_file_id}/sections | **Breaking change** section management was never used from the api
------------------------------
Beta routes; these are still subject to change.

Change|Route|Remarks
|--|--|--|
Added | **ANY** data/ | Added API for module formely known as iData / Card files.
Added  | **ANY** compliance/ | Added api for compliance (in beta)
Added | **ANY** search | Added API for AI search functionality
Added | **ANY** support/example_questions | Added api for AI questions  functionality
Added | **GET** documents/{document_id}/contents/{language} | Get the contents of a document in a certain language

## Changes in Zenya 7.3.0 Update 6

Change|Route|Remarks
|--|--|--|
Added | **ANY** documents/{document_id}/v{version}/contents | Added route to get document(version) contents
Added | **ANY** documents/{document_id}/v{version}/download | Added route to download the file of a document(version)
Changed | **GET** users | Added parameter user_types (The user types to return when getting users)
Changed | **POST** users/filter | Added parameter user_types (The user types to return when getting users)

## Changes in Zenya 7.3.0 Update 4

Change|Route|Remarks
|--|--|--|
Changed | **GET** cases/attachments/{attachment_id}/download | Parameter external_actor_identification_id renamed to external_user_unique_key

## Changes in Zenya 7.3.0 Update 3

| Change  | Route                                                                    | Remarks                                             |
| ------- | ------------------------------------------------------------------------ | --------------------------------------------------- |
| Added   | **GET** `/external_sources`                                              | Added a new property retrieve_data_after_selection (indicates if the full data should be retrieved after selection) and another property in the external_source_field_filter_mode (indicates if the field is hidden or not). |
| Added   | **GET** `/external_sources/{external_source_id }`                       | Added a new property retrieve_data_after_selection (indicates if the full data should be retrieved after selection) and another property in the external_source_field_filter_mode (indicates if the field is hidden or not). |

## Changes in Zenya 7.3.0.0

A lot of routes had the documentation updated to match the code

Change|Route|Remarks
|--|--|--|
Added | **ANY** attachments/stream | Added streaming for attachments
Changed | **POST** bearer_tokens | Added parameter automatic_login ()
Changed | **GET** campaigns | Added parameter include_shared (Whether or not to include the shared status in the response)
Changed | **GET** campaigns/{campaign_id} | Added parameter include_shared (Whether or not to include the shared status in the response)
Changed | **GET** campaigns/{campaign_id} | Added parameter include_last_share (Whether or not to include the last share in the response)
Changed | **GET** campaigns/{campaign_id}/invited_participants | Made the response a paged response
Changed | **ANY** campaigns/{campaign_id}/invited_participants | Added possibility to use an external invited participant
Added | **ANY** campaigns/{campaign_id}/shares | Added API for sharing campaigns
Changed | **GET** cases | Added parameter modified_since (filters on cases that have been modified since the given datetime)
Added | **ANY** cases/attachments/stream | Added streaming for attachments
Changed | **GET** events | Added filtering parameters for events
Added | **ANY** main_processes | Added API for processes
Added | **ANY** planning_activities/activity_types | Added activity types to the API
Changed | **POST** risks/control_templates | Property 'use_processes' added
Changed | **POST** risks/control_templates | Property 'use_code' added to enable the legacy code-field
Changed | **PATCH** risks/control_templates/{control_template_id} | Property 'use_processes' added
Changed | **PATCH** risks/control_templates/{control_template_id} | Property 'use_code' added
Added | **ANY** risks/control_tests | Added API for control tests
Changed | **GET** risks/controls | Added parameter minimum_role (returns only control for which the current user has at least the given role)
Changed | **GET** risks/controls | Added parameter control_testing_enabled (only return controls for which control testing is enabled/disabled)
Changed | **GET** risks/controls | Added parameter control_test_reviewing_enabled (only return controls for which control test reviewing is enabled/disabled)
Changed | **POST** risks/controls | Property 'allow_ad_hoc_review' added
Changed | **POST** risks/controls | Added ad-hoc review functionality
Changed | **POST** risks/controls | Property 'process_ids' added
Changed | **PATCH** risks/controls/{control_id} | Added ad-hoc review functionality
Changed | **PATCH** risks/controls/{control_id} | Property 'process_ids' added
Changed | **POST** risks/controls/filter | Added more filter options for control testing
Changed | **POST** risks/controls/filter | Added minimum role filter
Changed | **POST** risks/filter | Added archived filter
Changed | **GET** risks/filter/{filter_id} | Added include flags
Changed | **POST** risks/risk_templates | Property 'use_processes' added
Changed | **PATCH** risks/risk_templates/{risk_template_id} | Property 'use_processes' added
Added | **ANY** sanitizer | Added API to sanitize HTML
Added | **ANY** tokens/sharing_content_api | Added token-creation functionality for the sharing content API
Removed | **ANY** portals/{portal_id}/content_items/{content_item_id}/details | Removed unsupported API route

> NB: during this release some routes were added which are only for beta features, which could be changed or dropped later on. These were regarding audits, a new way to search and a new way to get support. Don't use these routes because they are very likely to be not compatible with a new release.

## Changes in Zenya 7.2.0.3

Change|Route|Remarks
|--|--|--|
Added | **POST** "cases/safer_causes/{safer_cause_id:int}/cases | Added functionality to create new case for a safer cause
Changed | **GET** campaigns | Added option to include the number of resolved invited participants in response

## Changes in Zenya 7.2.0.0

Change|Route|Remarks
|--|--|--|
Added | V5 of the API | Version 5 of the API has been introduced. This api version contains breaking changes in the users and user_groups api's. For now, the default api version will remain 4. In a future version the default api version will change to 5. If you use the users or user_groups api's, please upgrade to version 5 of the api to prevent errors in the future
Changed | **GET** attachments | Added GET operation
Changed | **GET** attachments/{attachment_id}/download | Added parameter fileType for thumbnail/preview functionality
Breaking change | **GET** campaigns | Introduced paging and property filtering
Breaking change | **GET** campaigns/{campaign_id} | Introduced property filtering
Changed | **PATCH** campaigns/{campaign_id} | Added option to archive campaigns
Added | **ANY** chat_messages/{chat_message_id}/opinions | Added functionality to manage chat message opinions
Added | **ANY** consequence_categories | Added functionality for consequence categories in Risk
Changed | **ANY** Panels | The image property was changed to an icon object
Changed | **GET** portals/{portal_id} | The image property was changed to an icon object
Changed | **GET** risks | Introduced filtering on card ids and on archived status
Added | **ANY** risks/{risk_id}/causes/suggestions | Added suggestions functionality for causes
Added | **ANY** risks/{risk_id}/consequences/suggestions | Added suggestions functionality for consequences
Added | **ANY** risks/{risk_id}/controls/suggestions | Added suggestions functionality for controls
Changed | **GET** risks/{risk_id}/issues/{issue_id}/attachments/{attachment_id}/download | Added parameter fileType for thumbnail/preview functionality
Changed | **GET** risks/{risk_id}/risk_evaluations | Added filtering on evaluation types
Changed | **GET** risks/controls | Added functionality to filter on card ids and archived status
Changed | **GET** risks/controls/{control_id}/control_tests | Added property filtering for review information
Changed | **GET** risks/controls/{control_id}/control_tests/{control_test_id} | Added property filtering for review information
Changed | **GET** risks/controls/{control_id}/control_tests/ {control_test_id}/attachments/{attachment_id}/download | Added parameter fileType for thumbnail/preview functionality
Added | **ANY** risks/controls/{control_id}/control_tests/{control_test_id}/control_test_reviews | Added control test review functionality
Changed | **GET** risks/controls/{control_id}/issues/ {issue_id}/attachments/{attachment_id}/download | Added parameter fileType for thumbnail/preview functionality
Added | **ANY** risks/controls/filter | Added functionality to make complex filters for controls
Added | **ANY** risks/filter | Added functionality to make complex filters for risks
Added | **ANY** tags | Added functionality to manage global tags which can be added to Zenya entities
Added | **ANY** timeline_events/{timeline_event_id}/opinions | Added functionality to manage timeline event opinions
Changed | **GET** user_groups | Added property filtering for total number of user groups
Changed | **GET** user_groups | Added functionality for filtering on user_ids, names and group types
Changed | **PATCH** user_groups/{user_group_id} | Added functionality to apply strict validation
Changed | **GET** user_groups/filter/{filter_id} | Added property filtering for total number of user groups
Changed | **GET** user_groups/members | Added parameter userGroupIds
Changed | **GET** users | Added property filtering for total number of users, and the list of user groups
Changed | **GET** users | Added property filtering for name and manager
Changed | **GET** users/{user_id} | Added property filtering for user groups
Changed | **GET** users/filter/{filter_id} | Added property filter for total number of users, and the list of user groups
Changed | **GET** users/me | Added property filter for the list of user groups
Removed | **ANY** risks/{risk_id}/inherent_scores | Functionality of how inherent scores are determined was changed
Changed | **GET** user_groups | Removed parameters include_start_portals, include_system_groups, include_members, 
Changed | **GET** user_groups/{user_group_id} | Removed parameter include_start_portal
Removed | **PUT** user_groups/{user_group_id} | This route was removed
Removed | **ANY** user_groups/{user_group_id}/members | This route was removed
Removed | **ANY** user_groups/{user_group_id}/members/{user_id} | This route was removed
Changed | **GET** user_groups/filter/{filter_id} | Removed parameter includeMembers
Changed | **GET** user_groups/members | Removed parameter user_group_ids
Breaking change | **GET** users | Removed parameter name_logincode_email_contains (renamed to name_login_code_email_contains)
Changed | **GET** users/{user_id} | Removed parameter include_statistics
Removed | **PUT** users/{user_id} | This route was removed

## Changes in Zenya 7.1.0.2

Change|Route|Remarks
|--|--|--|
Changed | **ANY** documents | The `document` DTO now gets a `language` property
Added | **GET** {portal_id}/panels/{panel_id} | Gets a portal panel
Fixed | **POST** {portal_id}/panels | Now returns panel id as defined in the data contract

## Changes in Zenya 7.1.0

Change|Route|Remarks
|--|--|--|
Removed | **ANY** documents/quick_codes | These routes were in the incorrect place
Added | **ANY** quick_codes | These routes were moved from 'documents' and were extended for 'question list' support
Added | **ANY** risks/risk_id/actions | Manage actions of a risk
Added | **ANY** risks/{risk_id}/issues/{issue_id}/actions |Manage actions of an issue
Changed | **GET** risks/controls | Extended to be able to get much more information about the controllers
Changed | **GET** risks/controls/{control_id} | Extended to be able to get much more information about the controllers
Added | **ANY** risks/controls/{control_id}/control_tests | Manage control tests
Added | **ANY** risks/controls/{control_id}/custom_control_test_questions | Manage custom control test questions
Added | **ANY** attachments | Create, get or download attachments
Added | **GET** events | Get events from the system
Changed | **GET** campaigns/{campaign_id} | Extended to be able to get much more information about the campaign
Added | **ANY** campaigns/{campaign_id}/chat_messages | Manage chat messages of a campaign
Added | **ANY** campaigns/{campaign_id}/target_groups | Manage target groups of a campaign
Changed | **GET** card_files/{card_file_id} | Extended to be able to get information about section of card files
Changed | **GET** card_files/{card_file_id}/fields | Extended to be able to get information about sections of fields of card files
Added | **ANY** card_files/{card_file_id}/sections | Manage sections of card files
Added | **ANY** portals/{portal_id}/panels | Manage panels of portals

## Changes in Zenya 7.0.0.3

Change|Route|Remarks
|--|--|--|
Changed | **GET** /cases/case_types/{case_type_id}/states | The `state` dto now also gets a `color` property

## Changes in Zenya 7.0.0

Change|Route|Remarks
|--|--|--|
Added | V4 of the API | Version 4 contains the reimplementation of Risk related api's, the previous version contain the old implementation of Risk api's
Removed | Windows and i+Sync authentication | The authentication methods *Windows* and *i+Sync* have been removed because it is technically impossible to use these on SaaS deployments.
Added | Status code 304 | When using a HEAD verb this code is returned when the resource hasn't been modified.
Added | Verb HEAD | When only the headers need to be requested.
Changed | **ANY** `risks/`| Because of the complete re-write of the 'Risks' module all existing routes have been touched and a lot of new have been introduced
Breaking change | **ANY** `feedback_campaigns/` | Because of the introduction of campaigns routes for the management of the campaigns have been introduced this very small api was moved from `campaigns` to `feedback_campaigns/`
Added | **ANY** `campaigns/` | Because of the introduction of campaigns routes for the management of the campaigns have been introduced
Added | **ANY** `boostparticipantapi/` | Because of the introduction of campaigns routes for the participant side of the campaigns have been introduced
Added | **ANY** `/users/me/application_state/{key}` | State of the user can now be managed
Added | **GET** `central_permissions` | Get the central permissions of Zenya and if the current user has the permission
Added | **GET** `central_permissions` | Get the central permissions of Zenya and if the current user has the permission
Changed | **GET** `content_items` | The validation of `after_last_visited_date_time` change to accept `yyyyMMddhhmmss`, instead of non supported date formats
Added | **GET** `license` | Get license of Zenya
Changed |**GET** `portals/recommended_links`| Added `text_is_exactly_with_synonyms` filter
Added  |**GET** `settings/{setting_names}`| Exposed extra settings via the api
Breaking change  |**GET** `settings/languages`| Changed the dto returned
Changed  |**GET** `users`| Added querystring `deleted_users`, which makes it possible to also get soft-deleted users.


