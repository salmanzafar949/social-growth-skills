# X: what we know

How sure we are: **[official]** the platform says so; **[code]** read in published code; **[data]** a third-party count (shows what goes together, not causes); **[opinion]** experienced creators, not proven.
Checked 2027-01-01 in github.com/xai-org/x-algorithm (version of 2026-12-24), default values only. X runs experiments and changes them.

## Ranking
- **Small-account window [code]:** a post can be lifted to about slot 15-16 in a feed when the author has 50,000 followers or fewer, it is under 2 hours old and it has under 200 home views. Not for replies or reposts. It looks at likes per home view, and the viewer must read the post's language.
- **Weights on the predicted chance of each action [code]:** copied link 20; quote 7; reply 5 (+15 between people who follow each other); share by message 5; follow 4; share 2.1; repost 1; like 0.7; link click 0.2; report -234; not interested -62; mute -59; block -31. X says it is wrong to read these as "one report cancels hundreds of likes".
- **Several posts by one author compete in one feed [code]:** 100%, 62.5%, 43.75%, down to 25%. Spread them out.
- **Posts from people the viewer does not follow count x0.75 [code].**
- **Length [official: https://docs.x.com/fundamentals/counting-characters]:** 280. Latin letters and common symbols count as 1; emoji, Chinese, Japanese and Korean as 2; any link as 23; names added automatically at the start of a reply as 0. Longer posts on paid plans and the 160-character bio are common knowledge [opinion, recheck].
- **Posts older than about 48 hours leave For You [opinion: two creators who read the code].**

## Labels
X's help pages refused our tools, so this section comes from search results that show parts of them. Open the page before you rely on it.
- **AI media [official, seen in search results: https://help.x.com/en/rules-and-policies/authenticity]:** X does not allow deceptive synthetic or manipulated media that is likely to cause harm, and may label such posts. We found no general rule that every AI-made post needs a label. Reports say that unlabelled AI video of armed conflict can cost a creator X's revenue sharing.
- So on X, a label for harmless AI media is **our advice, not a rule we found**: if realistic AI media could fool a viewer, say so in the post [opinion].
- **Paid and own-brand posts [official, seen in search results: https://help.x.com/en/rules-and-policies/paid-partnerships-policy]:** paid partnerships need the "Paid Partnership" setting under content disclosure. The page also appears to cover posts about a brand in which the person has a commercial interest, so founders should read it before promoting their own product.
- **Alt text [official, seen in search results: https://help.x.com/en/using-x/add-image-descriptions]:** up to 1,000 characters per picture; not for videos.

## Myths and unknowns
- No penalty for links and no reach bonus for paid accounts was found in the ranking code we searched. The trained model cannot be fully read, so this is not proof.
- No ranking weight for bookmarks or hashtags was found.
- Too many fast replies can limit an account. One creator was limited after 250+ in a day and now stays under 80 [opinion].

## Expectations
One creator who grew fast counted 1,722 posts: 7 in 10 stayed under 5,000 views and 3.4% passed 100,000 [data, one account: https://x.com/maximlevoshin/status/2134111191274328459].

## Credits
Method adapted, in our own words, from public articles by @MaximLevoshin, @Lucakraz, @cmsinvests and @thedankoe (December 2026 and January 2027).
