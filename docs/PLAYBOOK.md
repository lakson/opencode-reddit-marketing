# Reddit customer discovery playbook

Every prompt below is sent to your connected local AI client. The AI chooses the matching Redylot MCP tools; these are not shell commands. Replace example.com with your business URL. ExampleFlow is fictional. Search results, community rules, usernames and buying intent must come from the pages actually observed.

## 1. Describe the business and reuse its project

> Use Redylot for https://example.com. My product helps independent founders organize customer feedback. Ask only for missing details about the audience, problem, use cases and differentiators. Resume the existing project for that URL if it exists; otherwise save a project brief. Do not publish or send messages.

Expected tools: workspace_status → project_start by URL; project_create only when no saved project exists. Recreating the same website normally returns the original project, without erasing leads, drafts or quotas. Use project_update for deliberate changes.

## 2. Discover suitable subreddits

> Find up to five communities where people discuss this problem. Read each community’s rules and recent discussions. Show the fit, what promotion is allowed, restrictions on AI-generated text and links, and source URLs. Mark anything you could not verify.

Expected tools: reddit_search with communities:true → browser_observe → community_rules → browser_observe. An opened page is not yet evidence until observed. A community mentioning your topic is not automatically permission to advertise there.

## 3. Find buying intent and save leads

> Search for people asking for alternatives, recommendations or help with the exact problem my product solves. Open each candidate and check the actual question and rules. Save relevant, accessible discussions with observed excerpts, URLs, a fit score and a reason. Show five vertical lead cards per page. Stop after this research batch.

Use queries such as “recommend feedback tool”, “alternative to feedback spreadsheet”, and “how do you organize customer feedback”, adapted to the business. Search through Chrome; there is no Reddit API token to configure and no hidden JSON endpoint to scrape.

A useful qualification note records the stated problem, requested solution, product fit, objections, recency and the next helpful action. Scores are an AI judgment, not a probability of purchase. Never infer private characteristics or invent budgets, urgency, purchases or past conversations.

Expected tools: reddit_search → browser_observe → browser_open → browser_observe → draft_context with purpose:qualify → lead_save → lead_list. Save the relevant author only if the username was observed. A preview is a saved text excerpt; it is not a live image or scraped profile.

## 4. Browse cards and paginate

> Show my qualified leads with a score of at least 70, five per page. Include the observed preview, why it fits, the community and the source. Tell me the total and whether another page exists.

> Show the next page with exactly the same filters. Keep the selected lead’s saved ID when I refer to a card.

Expected tool: lead_list with projectId, minScore:70, page:1, limit:5, then page:2. Use page or offset, never both. Interactive cards depend on MCP Apps support; text clients receive vertical Markdown cards. A page contains saved matching leads, not every result on Reddit. Do not claim to have searched all Reddit.

## 5. Draft a useful comment

> Read the discussion for the selected lead and its community rules. Write a short reply that answers the question with practical advice. Mention my product only if useful and permitted, and disclose my affiliation. Do not invent personal experience. Save the draft and show its sources and rule concerns. Do not publish yet.

Expected tools: lead_get → browser_open → browser_observe → community_rules → browser_observe → draft_context purpose:comment → draft_save kind:comment. The user’s language and the community’s tone matter more than a sales template. If product mentions or AI-written replies are banned, explain that constraint and skip the promotional contribution.

## 6. Publish the requested comment and capture its link

> Publish the exact saved comment I just reviewed. Verify the new comment on Reddit, record its own permalink against the saved draft, then close only the matching Redylot publication tab. If the result is uncertain, stop and report what you observed.

Expected tools: draft_open → browser_observe → browser_type on a fresh editor ID → browser_observe again → draft_publish on the fresh submit control → browser_observe → intervention_record with draftId, exact comment permalink, verified:true and closeTab:true.

Public post and comment publishing executes on the user’s instruction without a separate extension approval popup. The host AI client may still require its own tool confirmation. A click, a prepared editor or a success-looking button is not proof of publication. Capture the actual new content and permalink. Do not automatically retry a submission with an uncertain outcome. Tab-close failure does not justify publishing again.

## 7. Create and publish a post

> Read the rules of this selected community. Draft an original post from these release notes, with a clear title, useful details, limitations and my affiliation. Save the post for review and point out any flair requirements. Do not publish until I ask.

After review:

> Publish this saved post in its intended community, verify the post’s permalink and record it. Keep the tab open this time.

Expected tools: community_rules → browser_observe → draft_context purpose:post → draft_save kind:post with title and submit URL → draft_open → observed title/body fills → draft_publish → verify → intervention_record with closeTab:false. Reddit may require flair, eligibility or manual steps; stop if the form cannot be completed through supported observed controls.

## 8. Warm up through genuine participation

> Configure a warmup plan for the communities I select. Use my timezone. Allow 2 browsing actions, 3 searches, 6 scrolls and at most 1 useful comment daily, with a minimum 2-minute interval. Set upvotes and DMs to zero unless I explicitly change them. Show the remaining budget and wait time, then run one requested step.

> Run one search about customer feedback in the allowed community. Observe the discussion list and summarize what people need.

> Scroll once when the interval permits. Do not loop or post anything.

> Pause my warmup plan now.

Expected tools: warmup_configure → warmup_status → one warmup_step → warmup_status. Pause with enabled:false. The budget is an upper limit, not a target. Warmup runs during the user’s session, not on an unattended background schedule. It does not guarantee karma, account safety, reach or sales. If the user requests an individual upvote, it must reflect a real choice and requires Chrome approval; never coordinate votes or use votes to promote an account.

## 9. Handle an invited DM or existing conversation

> This person invited a private reply. Save the observed username on the selected lead. Open only that Reddit Chat conversation, ask before sharing its private context, and draft one relevant reply. Show the exact recipient and text. Do not send until reviewed.

> Prepare that saved message, then request the separate Chrome send approval. After I approve, observe the conversation and verify whether it was sent. Record only what you can verify.

Expected tools: lead_update username → dm_open → dm_observe → draft_context purpose:dm → dm_draft_save → dm_prepare → dm_send → approved observation → dm_verify. Private reads, private screenshots, message preparation and sending retain individual Chrome reviews. Recipient and editor IDs must come from the selected conversation. A DM click records an attempt, not guaranteed delivery or a read receipt. Do not use bulk outreach, background inbox sync or unsolicited repeated follow-ups. Respect Reddit restrictions and the recipient’s wishes.

## 10. Follow up and track replies

> Resume my project. Show contactable leads with follow-ups due and summarize the replies already recorded. Exclude won, lost, archived and do-not-contact leads. Suggest useful next actions, without posting or messaging.

> With my approval, read this selected conversation and save the incoming reply. Set an appropriate follow-up date in my timezone.

> Mark this person do not contact and cancel their future follow-up.

Expected tools: project_start → lead_list dueOnly:true → lead_get → approved dm_observe → dm_record_received → lead_update. Follow-up dates are local records; they do not schedule an automatic send or an email reminder. Account onboarding emails are separate from this Reddit workflow.

## 11. Record commercial outcomes the user reports

> I confirm this saved lead became a customer and paid 29 USD. Mark it won, record the amount and add this note. Do not infer revenue for other leads.

Expected tool: lead_update with stage:won, revenue:29 and notes. The revenue field is a user-entered numeric amount; state the currency in notes. It is not a Stripe import or verified attribution system. Redylot does not guarantee a commercial outcome.

## 12. Customize writing and project limits

> Make future comment drafts concise, practical and in my audience’s language. Avoid invented experience, respect rules and disclose my affiliation when relevant. Save this preference without resetting existing usage.

Expected tools: project_start → project_update with a merged prompts map or policy. Preserve the other prompt entries and existing policy values. draft_context returns the saved purpose-specific prompt to the host AI; Redylot itself does not call an extra model for copywriting.

## Diagnose before retrying

| Symptom | Useful next step |
| --- | --- |
| No Redylot tools | Confirm the local client is supported; restart it fully after setup. |
| Extension not detected | Start the AI client, rerun setup if prompted, then use Try again in the extension. No pairing token or extension ID is required. |
| Extension says Connected but tools disagree | Ask for workspace_status in the same client/workspace. Fully quit older AI clients, update setup, and restart. |
| Invalid/inactive key or two computers already active | Open the Redylot dashboard. Check the paid license and computer activations; do not bypass access checks. |
| Control hidden, stale or covered | Observe again, select the visible editor in the intended form and use a fresh control ID. Do not click guessed coordinates or reuse old IDs. |
| Daily quota or minimum interval reached | Inspect warmup_status or the returned wait time and respect it. Do not reset policy or create duplicate projects to bypass limits. |
| Private review declined or expired | Stop that action. Resume only when the user asks again. |
| Uncertain publication or DM send | Inspect the actual thread/conversation first. Never automatically repeat the submission. |
| CAPTCHA, login challenge, account restriction or rate limit | Stop; let the user handle access manually. |
| Reply or post not visible | Report the observed state; Reddit moderation and availability are outside Redylot’s control. |

## What stays local

Projects, prompts, leads, drafts, activity and follow-up records live under ~/.redylot unless REDYLOT_HOME changes it. Local clients on one computer can share that workspace and Chrome agent. Separate computers do not automatically synchronize it. One paid license supports up to two computers; multiple AI apps on one computer share one activation. The AI provider still processes the context you give it, and Redylot’s backend checks the license. Avoid including secrets or unnecessary private information in prompts or repositories.
