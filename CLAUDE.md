# Gym Plan project notes

Static workout tracker (`index.html`, served by GitHub Pages from `main`). There are three workouts in the `DAYS` list at the top of the script: Chest, Back and Legs.

The user trains two or three days a week, mainly Chest and Back, and Legs only some weeks. Workouts are not tied to dates, so do not add numbered days, weekday names or clock times. `EXTRA_LEGS` holds optional leg sets shown on Chest and Back; they do not count toward finishing the workout. `RULES`, `BEFORE` and `AFTER` are shared by all workouts.

The page has a bottom bar with three pages (Workout, Food, Rules). On Workout only one exercise card is open; when its last set is ticked, the next one opens once the rest ends, so there is time to type the weights. The open card plays its demo video once by itself, muted, then rests on a picture to save battery; the user asked for this and for "Clear sets" to stay at the top of the Workout page.

Logged weights are saved on the phone under the ids `d5`, `d6`, `d7` by exercise position. Keep those ids, and keep exercises in the same order, or saved weights will show under the wrong exercise.

## Ask before changing

The user is not a programmer. When they ask a question about an idea ("isn't that better?", "can we do this?"), do not build it. Explain in plain words why it is the way it is, the benefits and drawbacks, and your recommendation, then wait for a clear yes. A direct request ("add this", "do it") is a yes.

## Version and update pop-up

Every change the user can see must add a new entry at the top of `CHANGELOG` in `index.html` (next version, date, one short plain line per change). The first entry sets the app version, fills the in-app "Updated to version" pop-up, and tells phones holding an older copy to reload. Without it the user gets no pop-up.

Use the color tokens in `:root` for new styles, never fixed colors, so all themes and the colors picked in Settings keep working.

## Exercise demo videos

When asked to find, add, or replace YouTube videos for an exercise:

1. **Search DeltaBolic first.** Channel: Andrew Kwong (DeltaBolic), https://www.youtube.com/@DeltaBolic/shorts. His Shorts are the preferred source. Search with the channel name plus the exercise, for example `DeltaBolic shorts leg extension`, and look for his titles ("The PERFECT ...", "Do ... LIKE THIS!"). Use a video only if it is the exact exercise.
2. **If DeltaBolic has no matching video**, find another short YouTube video (a Short, or the shortest clear form demo) for that exercise.
3. Use the video ID from the URL (`youtube.com/shorts/<ID>`). YouTube cannot be opened from the cloud sandbox, so channel credit and playback cannot be checked there. Tell the user the videos are unverified and ask them to play each once.
4. Videos the user has said work should not be replaced unless asked.

## Workflow

Make changes on the designated branch, then open a pull request into `main` and merge it, because GitHub Pages builds from `main`.

## Drop set definition (keep every workout consistent)

The page defines a drop set once (`DROP_SET_RULE`, `DROP_HINT_PIN`, `DROP_HINT_DB` at the top of the script). Reuse those constants for any new exercise instead of writing new wording:

- A drop set is how you finish the last set, not an extra set.
- Start the last set with the same heavy weight as the set before and rep to failure.
- With no rest, lower the weight by about 20 to 30% (dumbbells about 2 steps, machine pin 2 to 3 plates) and rep to failure again, then drop once more and go to failure a third time.
- The "Drop-set weight" box holds the first drop weight.
