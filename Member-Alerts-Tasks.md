# Member Alerts

Certain actions trigger specific Member Alerts (tasks) to be created for a user.  For example, when a new user is entered in to the system, an alert to take the person's photo is created.  When a new user without a photo signs in for the day, an email is sent out to the team to perform the task.  When a member's membership ends, an alert is created to take their photo down from the wall.  

You can view all open Member Alerts in the staff:task page.

## Resolving, Muting, and Assigning

- **Resolve:** Indicates a task has been completed. Example: The photo has been taken down.
- **Mute:**. Indicates the task was not, and will not be completed.  Example:  We are going to leave the photo up.
- **Assigned:** The task is not completed, but will be by a specific team member.
- **Notes:** You can save notes about a task.  Example: Waiting on photo for haircut appointment.  When muting a task the note is required to indicate why it was not completed.

## Triggers

- **Periodic Check**
  - Runs every hour (crontab)
  - Checks for exiting members
    - triggers Exiting Member
  - Checks for stale members
    - Creates STALE_MEMBER Alert