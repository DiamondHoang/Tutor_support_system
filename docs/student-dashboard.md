# Student dashboard

The page at `/student/dashboard/` shows a signed-in student two lists:

- **Today Sessions**: active enrollments whose session is `scheduled` or `ongoing` and takes place on today's
  weekday, sorted by start time.
- **Advising Sessions**: advising sessions of the enrolled classes within the next 7 days.

Users without a student profile are sent back to the sign-in page.

The code is in `students/views.py` (`dashboard`) and `students/templates/students/dashboard.html`.
