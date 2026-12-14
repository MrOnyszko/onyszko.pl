# The Flowkey could be even betterA few weeks of piano practice with Flowkey surfaced three UX flaws, so I designed the features I wished I had: a returning-user home page, a song preview that shows the difficulty, and saved practice sections.

## Context

I've been practicing piano for the last few weeks. I tried it last year, but it didn't stick, so this time I'm building a daily habit of short practice sessions, from 15 to 25 minutes long. As a total beginner, I needed guidance, so I renewed my Flowkey subscription because it's a decent app.

After a few weeks of practicing, I noticed a few UX flaws that make my sessions less productive and less enjoyable. I am a software engineer and since I'm into product design, I decided to give it a try myself and design the features I wished I had.

## Home page

The current home page feels like it doesn't belong to me and it is crowded. It shows 3 songs at the top, under the greeting text. I'm not sure what the rules are for showing them. Two of them are ones I practiced. The last one seems to be random. The first one is wider than the others for some reason which makes the cover image look weird.

Then, under that, there is a section called "Continue Learning". At first glance it doesn't make sense. After thinking it through, I realized that it is a mix of courses, guided songs, songs I practiced, and songs I just "looked up". Below that there are other sections: "You Might Also Like..." with recommendations, "Guided Songs", and "Your Favorites". Most of the home page is built around content.

![Home Page](screenshots/01_flowkey_home.png)

What I would really need is something that lets me quickly resume the last song I practiced and shows my progress. I quickly drew something like this:

![Home Page - Returning User](design/Home-Page-Returning-User.png)

It shows, in order: "Last song card", "Songs in progress", "Courses in progress", and "Your favorites" sections. It is all about the user's progress and user's content. The last song card lets the user start practicing quickly because it skips the modal and goes to the player. The new home page shows what is valuable to the user and it reduces friction.

It could look like this for a new user.

![Home Page - New User](design/Home-Page-New-User.png)

It is simple. It lets you start a song or a course. It could be even better if it was designed for different users at different stages of their development. It requires users data I don't have so I settled for this simple version.

## Song Preview

The second issue I have is discovering songs. Whenever you tap a song card, you will see a modal like this:

![Preview Song](screenshots/02_flowkey_home_song_modal.png)

It lets you favorite, switch level, and start learning. The problem is I can't see how hard it is. I can't tell just from the listening because I am total beginner. I would like to see the notes, how it is played, and how long it is. Moreover, it seems to me that tapping "Learn Song" might let the system know I am learning it, but I just wanted to see what is inside. I quickly drew something like this:

![Preview Song](design/Home-Page-Song-Preview.png)

I think it solves the issue. I can see what the player is showing, and I don't have to tap "Learn Song" anymore just to see what is inside.

> I rarely use the Songs tab and Search tab, so I didn't design anything for that.

## Player page

The next one is the player page. I think it is decent and overall the UX is good, but it could be even better. Let's go quickly through it.

![Player](screenshots/04_flowkey_player_wait_mode.png)

You can select wait mode, so it waits for you, or pace mode, so you can play along.

![Player](screenshots/05_flowkey_player_repeat.png)

You can repeat a given section to focus on it.

![Player](screenshots/06_flowkey_player_select_hand.png)

You can play left hand, right hand, or both.

![Player](screenshots/07_flowkey_player_wait_mode_repeat_both_hands.png)

> This UI is relatively new. Not sure if it is better. The actions in tooltips are too small and hard to tap.

This is a very powerful tool. Whenever you start mastering any song, you have to climb the ladder. You start with a short chunk of the song, master the left hand, then the right hand, then both hands. Then you increase the pace and move on to the next chunk, and finally you have to master the transition between the two.

Here is the problem I am facing. I have to select those sections each time I practice. I can't save them. I can't combine them. On top of that imagine you want to select 33 bars and then you accidentally tap the repeat icon which removes it and you have to start over. All of it takes time and it is annoying. While designing it I came up with something like this:

![Player](design/Player-Sections-Save.png)

Next to the repeat icon there is another one for saved sections. At the end of the section there is a "Save Section" button and a "Plus" button that creates a new draft section.

![Player](design/Player-Sections-Saved-Modal.png)

You can view all saved sections, toggle which ones are active, and practice them with a single tap. Thanks to that, you don't have to recreate them in each session. Your practice setup becomes part of the song itself: open the same piece next day, and the sections you built are already there.

I also like that the user creates sections while playing, in the moment. When you're exploring a song, you don't know in advance which bars will turn out to be tricky. You discover them as you go, so the tool for marking a section should be there. Over time, the list of sections grows naturally, and it reflects the real shape of the song: the parts I stumble on, the transitions I need to drill, the phrases that finally clicked.

Giving the user both the tools to create a section on the spot and a saved list that persists between sessions feels like the right balance. Creating on the spot keeps the exploration flowing; the saved list means none of that work is lost when the session ends.

Of course, this idea isn't fully finished. It solves the problem I had, but it also opens a bunch of new questions that I haven't designed answers for yet.

- How do you remove a section? I don't want a section to disappear with a single tap, so there's probably a confirm step or a swipe action hiding somewhere.
- Is the tooltip for the sections list a good design choice? I am not sure if it is true. Maybe the list should slide in from the right side as a panel.
- How do you edit a section? Should you even edit it?
- What happens when there is a gap between two active sections? If S1 is bars 1-8 and S2 is bars 20-26, does the player jump over bars 9-19, or play through them? I think jumping over them is good, but then the user needs a clear signal that bars in between were skipped.
- What if two sections overlap? Should they merge, or does the player simply play the union of bars? Should you disallow creating overlapping sections? Should you allow nesting them?

None of these are blockers, but each one is a small design decision on its own. That's a good sign, I think. It means the core idea is strong enough to carry its own set of edge cases, and working them out is the next layer of the design.

## Conclusion

Flowkey is a solid app. The core practice experience is genuinely good, and that's why I keep paying for it. But the flaws above all share one theme: the app is built around content, while I'm a person who wants to make progress. The home page pushes a catalog at me instead of showing where I left off. The more options you have the harder it is to choose. The song preview makes me commit with "Learn Song" before I even know if a song is right for me. The player has powerful tools, but I have to rebuild my practice setup every single session.

All three fixes come down to the same idea: remember what I've done, and let me pick up exactly where I stopped. A returning-user home page with the last song front and center. A preview that shows the sheet music and difficulty up front, without forcing a commit. Saved sections that turn the player from a tool I reconfigure into one that knows my routine.

None of these are hard to build. They're all about surfacing state I've already created through practicing.

There is still a lot left to explore:
- What should happen when I finish a song?
- How the app should react after a week away?
- How saved sections could grow into a personal practice plan rather than just a list?
- How sections can track mistakes and "mastery" level to let user know to move on to the next parts of the song? It is tempting to play parts that you are already good at.
- How can the app implement Spaced Repetition System to optimize skill retention? Does SRS even apply to such skill?

There is a lot of ideas that could be explored. But Flowkey already has the practice experience down. The next layer is remembering the person practicing it.

## Key points

1. Flowkey is built around content. A returning user needs it built around progress instead.
2. The home page should show the last song first, plus songs and courses in progress.
3. The song preview should show the notes, difficulty, and length without forcing a "Learn Song" commit.
4. The player should let you save practice sections, so your setup survives between sessions.
5. All three fixes share one idea: remember what I've done, and let me pick up where I stopped.