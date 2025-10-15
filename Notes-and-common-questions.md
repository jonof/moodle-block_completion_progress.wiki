# Moodle activity completion versus the Completion Progress bar

The Completion Progress block draws its data from [Moodle's core activity completion system](https://docs.moodle.org/en/Activity_completion). It applies limited additional embellishment to that information.

[This is how the block processes completion information](https://github.com/jonof/moodle-block_completion_progress/blob/2022040400/classes/completion_progress.php#L538) and [represents it in the progress bar](https://github.com/jonof/moodle-block_completion_progress/blob/2022040400/classes/output/renderer.php#L170):

1. If Moodle says the activity is ![](https://raw.githubusercontent.com/jonof/moodle/MOODLE_39_STABLE/pix/i/completion-auto-n.png) 'Not completed', but there is a submission, then the cell will show 'submitted' (yellow 🟨).
2. Or if Moodle says the activity is ![](https://raw.githubusercontent.com/jonof/moodle/MOODLE_39_STABLE/pix/i/completion-auto-fail.png) 'Completed (did not achieve pass grade)', and there is a submission that is ungraded, then the cell will also show 'submitted' (yellow 🟨).
3. Otherwise, the cell will represent Moodle's activity status:
   * ![](https://raw.githubusercontent.com/jonof/moodle/MOODLE_39_STABLE/pix/i/completion-auto-n.png) 'Not completed' and not yet past expected by date = blue 🟦.
   * ![](https://raw.githubusercontent.com/jonof/moodle/MOODLE_39_STABLE/pix/i/completion-auto-n.png) 'Not completed' and past expected by date = red 🟥.
   * ![](https://raw.githubusercontent.com/jonof/moodle/MOODLE_39_STABLE/pix/i/completion-auto-y.png) 'Completed' = green 🟩.
   * ![](https://raw.githubusercontent.com/jonof/moodle/MOODLE_39_STABLE/pix/i/completion-auto-pass.png) 'Completed (achieved pass grade)' = green 🟩.
   * ![](https://raw.githubusercontent.com/jonof/moodle/MOODLE_39_STABLE/pix/i/completion-auto-fail.png) 'Completed (did not achieve pass grade)' = red 🟥.

Whether a 'submission' exists and what counts as 'graded' is [specially queried](https://github.com/jonof/moodle-block_completion_progress/blob/2022040400/classes/completion_progress.php#L591) only for core Assignment, Workshop, and Quiz activities.

Completion Progress relies on activities being sensibly configured, and for other plugins, their code telling the full truth to the Moodle completion system. So if another plugin is lying or leaving out details when it reports completion to Moodle, that should be reported to that plugin's developer because the same lies will be being told in the core 'Activity completion' report.

# Restoring a backup causes instances of the Completion Progress block to be lost

([True as of Moodle 4.3](https://github.com/moodle/moodle/blob/v4.3.0/backup/moodle2/restore_stepslib.php#L4422)) Code in Moodle's restore feature will ignore instances of a block if there is a perfect match in the course with another block of the same type and display settings, and if the configuration of the blocks is identical. To avoid this, ensure that each instance of the Completion Progress block in a course has a unique configuration, for instance by giving each a unique alternate title.