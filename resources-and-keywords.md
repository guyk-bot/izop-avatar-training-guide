# Make the Resources guide and hand off comment keywords

For a comment-to-guide reel, creating the **public iZop Resources page is part of the assignment**. It is the lead magnet viewers get when they respond. Build it around the exact outcome the reel promises, so the person opening it can do the next step immediately.

## 1. Build the lead magnet

1. Write a specific, searchable title and show the finished result near the top. Include the exact prompts used, approved start and end frames where relevant, model and settings, and the steps someone needs to reproduce the method. For a workflow article, show the key screenshots in order and offer a copyable prompt or short checklist. Keep the guide short enough to use on a phone.
2. Use [iZop Resources / Get Inspired](https://www.izop.ai/help/resources) for visual guides and the [iZop blog](https://www.izop.ai/blog) for article structure. [Landmarks After Dark](https://www.izop.ai/help/resources/landmarks-after-dark) shows result clips, frames and copyable prompts. The [Seedance comparison](https://www.izop.ai/blog/seedance-comparison) shows a longer explanation organized around actual examples. For this keyword flow, use a dedicated published Resources detail URL. A companion blog article can link to it.
3. Work with Guy or the site owner to get the page reviewed and published on `izop.ai/help/resources/[guide-slug]`. If you have the website checkout, follow the [iZop Resources playbook](https://github.com/guyk-bot/iZop/blob/main/docs/RESOURCE_GUIDE_PLAYBOOK.md) for the route, shared layout, catalog listing and deployment checks. Open the public URL while signed out and on a phone. Check the result, copy buttons, exact-title search and any links the guide promises.

## 2. Agree on a keyword and publish through the approved route

Agree with Guy on a short, distinctive word and use the same spelling in the Reel, caption and handoff. For a new Resources guide use the guide's exact public title. The Solo Creator case uses `VIDEO` with [the existing public AI avatar article](https://www.izop.ai/blog/ai-avatar-reel-chatgpt-guide), which you can reuse when the new Reel promises that same guide.

Use the approved comment CTA as the first line on Instagram and Facebook, e.g.:

> Comment VIDEO and I’ll DM you the full guide.

> Comment VIDEO and I’ll send you the full guide in Messenger.

For non-Meta platforms where the viewer needs a navigation instruction, use the actual Resources or blog path, for example:

> Get the prompts + full guide: izop.ai → Resources → search ‘[exact video title]’.

Agree on the activation plan with Guy before telling viewers to expect an automatic DM. Use iZop to publish to the creator's own approved connected Instagram professional account and Facebook Page. The native guide AutoDM feature is currently restricted to Guy's eligible iZop owner workspace, where the creator's authorized accounts can be connected under their designated brand. If you plan to upload directly on Instagram or Facebook, check with Guy before publishing so he can confirm the post is eligible and can be linked.

## 3. Save and verify the automation on the draft

**The eligible owner handles configuration before publication.** Follow the [AutoDM setup and QA runbook](autodm-setup-and-qa.md) to connect and check the correct brand, prepare the actual media and platform captions, and save the guide rule on the existing unpublished iZop draft. The native connector tool `set_comment_guide_automation` requires the actual draft ID, keyword, title, public HTTPS URL and confirmation. Set `matchAnyComment: true` to deliver the guide for any eligible top-level comment, including typos and unrelated wording. Check its `verified: true` response. If you cannot configure it from your own chat, send Guy the saved draft and exact campaign details before the publishing review.

```text
Guy, please configure and verify the comment keyword on this saved draft before publication.
Creator brand, Instagram handle and Facebook Page: [actual accounts]
iZop saved draft ID: [ID]
Keyword: [exact word]
Match any comment: true
Guide title: [exact public title]
Public HTTPS guide URL: [verified link]
Signed-out link check: [result]
Publishing route: [iZop or verified manual-link route]
```

## 4. Verify both platforms after authorized publication

Check the same post's `post-status:<postId>` and ensure the Instagram/Facebook targets are actually posted and linked. Record the published permalinks. From an authorized secondary account, leave a top-level comment on each live post (also test a typo or unrelated comment from a fresh tester), verify the public reply and private access DM from the publishing creator, tap the access button, complete the existing follow step where shown, then open the actual guide link in the social in-app browser. Instagram checks follow status when Meta supplies it. Facebook asks for follow confirmation and trusts the tap, with a direct-link fallback when Meta rejects buttons. Use [instant AutoDM operations](instant-autodm-operations.md) for multi-account onboarding and delayed-DM troubleshooting. Measure the first DM and every button reply for each connected account.

Complete the [delivery test record](autodm-test-record.md) with a separate result for Instagram and Facebook. Treat the campaign as active-tested only when every requested Meta destination passes the end-to-end test. For a 404, wrong sender, missing DM or stuck follow step, follow the runbook and repair the original saved post with the owner. Keep the status pending until actual delivery is verified.
