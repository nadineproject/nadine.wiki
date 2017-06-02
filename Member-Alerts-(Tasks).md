# Member Alerts

Certain actions trigger specific Member Alerts (tasks) to be created for a user.  For example, when a new user is entered in to the system, an alert to take the person's photo is created.  When a new user without a photo signs in for the day, an email is sent out to the team to perform the task.  When a member's membership ends, an alert is created to take their photo down from the wall.  

## Resolving, Muting, and Assigning

- **Resolve:** Indicates a task has been completed. Example: The photo has been taken down.
- **Mute:**. Indicates the task was not, and will not be completed.  Example:  We are going to leave the photo up.
- **Assigned:** The task is not completed, but will be by a specific team member.
- **Notes:** You can save notes about a task.  Example: Waiting on photo for haircut appointment.  When muting a task the note is required to indicate why it was not completed.

## Alerts
 - PAPERWORK: Received Paperwork
 - MEMBER_INFO: Enter & File Member Information
 - MEMBER_AGREEMENT: Sign Membership Agreement
 - TAKE_PHOTO: Take Photo
 - UPLOAD_PHOTO: Upload Photo
 - POST_PHOTO: Print & Post Photo
 - ORIENTATION: New Member Orientation
 - KEY_AGREEMENT: Key Training & Agreement
 - STALE_MEMBER: Stale Membership
 - ASSIGN_CABINET: Assign a File Cabinet
 - ASSIGN_MAILBOX: Assign a Mailbox
 - REMOVE_PHOTO: Remove Picture from Wall
 - RETURN_DOOR_KEY: Take Back Keycard
 - RETURN_DESK_KEY: Take Back File Cabinet Key
 - REMOVE_MAILBOX: Remove Mailbox

## System Alerts

System alerts can only be resolved automatically when the system detects the issue has been resolved.

 - MEMBER_INFO
 - MEMBER_AGREEMENT
 - UPLOAD_PHOTO
 - KEY_AGREEMENT
 - STALE_MEMBER

## Persistant Alerts

These alerts apply to members even if they are inactive.  
 - REMOVE_PHOTO
 - RETURN_DOOR_KEY
 - RETURN_DESK_KEY
 - REMOVE_MAILBOX

## Triggers

- **Periodic Check**
  - Runs every hour (crontab)
  - Checks for ending membership
    - Triggers Ending Membership
  - Checks for stale members
     - Creates STALE_MEMBER Alert
- **Ending Membership**
  - Checks if the profile has a photo
    - Resolves POST_PHOTO
    - Creates REMOVE_PHOTO
- **New Membership**
  - Checks for missing Membership Information file
    - Creates PAPERWORK and MEMBER_INFO
  - Checks for missing Membership Agreement file
    - Creates MEMBER_AGREEMENT
  - Checks for missing profile photo
    - Creates TAKE_PHOTO and UPLOAD_PHOTO
  - Creates POST_PHOTO and ORIENTATION
- **Profile Save**
  - Checks for profile photo
    - Resolves TAKE_PHOTO
    - Resolves UPLOAD_PHOTO
- **File Upload**
  - Checks for Membership Information file
    - Resolves PAPERWORK
    - Resolves MEMBER_INFO
  - Checks for Membership Agreement file
    - Resolves MEMBER_AGREEMENT
  - Checks for Key Agreement file
    - Resolves KEY_AGREEMENT
- **Sign In**
  - Resolves STALE_MEMBER
- **New Desk**
- **Ending Desk**
- **New Key**
- **Ending Key**
- **New Mail**
- **Ending Mail**