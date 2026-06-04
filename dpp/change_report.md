# Project Change Report

This report details the modifications, bug fixes, and new features implemented in the `send.py` script and related configuration files.

## Version 1: Initial Improvements and Bug Fixes

### Summary of Changes:
*   **Code Consolidation and Readability**: Refactored and organized the codebase for better structure and maintainability.
*   **Error Handling**: Improved error handling mechanisms, particularly around file operations and external API calls.
*   **Configuration Management**: Standardized configuration loading using `ConfigParser` and ensured default values for new settings.
*   **Thread Safety**: Implemented `threading.Lock` for `smtp_count` to prevent race conditions in multi-threaded environments.
*   **F-string Syntax Fix**: Corrected f-string syntax where backslashes were causing `SyntaxError` in Python 3.11.
*   **MX Resolution Logic Restoration**: Reinstated the logic to dynamically resolve MX records for direct email sending when `smtpserv` is set to `{mx}` in `setup.ini`. This ensures the "sending without SMTP" feature works as intended.
*   **Configuration Key Mismatch Fix**: Corrected the `BindLink` function to use `useredirect` from `setup.ini` instead of `useRedirect`.

## Version 2: Two-Step Email Thread System, Link Rotation, Email Masking, and Letter Rotation

### Summary of Changes:
*   **Two-Step Email Thread System (New Feature)**:
    *   **`_send_single_email` Function**: A new helper function `_send_single_email` was introduced to encapsulate the logic for sending a single email, making the `Sendout` function cleaner and supporting the two-step process.
    *   **Email Threading Headers**: The `_send_single_email` function now generates a `Message-ID` and correctly sets `In-Reply-To` and `References` headers for the second email to create a conversation thread.
    *   **Step 1: Subject-Only Email**: The `Sendout` function now first sends a plain text email with a subject randomly chosen from `subject.txt` and a body from `plain.txt`.
    *   **Delay Between Steps**: A configurable delay (`delay_between_steps` in `setup.ini`) is introduced between sending the first and second emails.
    *   **Step 2: HTML Follow-up Email**: After the delay, a second HTML email is sent as a reply, using content from `letter.html`.
    *   **Formal From Address**: Added `GetFormalFromEmail` function to allow selecting a 'From' address from `formal.txt` for the second step, if configured.
    *   **New Configuration Options**: `setup.ini` now includes `plain_file`, `subject_file`, `formal_file`, `letter_file`, `delay_between_steps`, and `use_formal_from` in the `[MAIN]` section to control the new two-step email system.

*   **Random Link Rotation (New Feature)**:
    *   A new tag `{link}` has been introduced. When this tag is present in the email content, the script will randomly select a URL from `link.txt` and substitute it.
    *   A new configuration option `link_file` has been added to the `[MAIN]` section of `setup.ini` to specify the path to `link.txt`.

*   **Email Masking (New Feature)**:
    *   A new tag `{masked_email}` has been added. When used, it will display a masked version of the recipient's email (e.g., `ja*******83@comsand.com`).

*   **Letter Rotation (New Feature)**:
    *   The `letter_file` option in `setup.ini` can now point to a directory. If it's a directory, the script will randomly select an HTML file from that directory to use as the `letter.html` content.

*   **Security Bypass**: The `checkkeycode` function has been modified to `return True` to bypass the license key check, allowing the script to run without a `.key` file.

## Preserved Features

All existing features, including the MX sending without SMTP functionality, have been preserved. The logic for handling `{mx}` in the SMTP server setting has been retained and made more robust with improved MX record lookup.

## How to Use the Improved Script

1.  Save the improved script as `send.py`.
2.  Ensure `setup.ini` and `smtp.txt` (if `loadsmtp` is True) are correctly configured in the same directory.
3.  Ensure `leads.txt`, `plain.txt`, `subject.txt`, `formal.txt`, `link.txt`, and `print.html` (if using screenshot feature) exist in the same directory.
4.  If `letter_file` in `setup.ini` points to a directory, ensure that directory contains at least one HTML file.
5.  Install required Python packages: `python3.11 -m pip install html2image colorama dnspython tld requests python-dateutil`.
6.  Run the script: `python3.11 send.py`

This improved version addresses several stability, readability, and maintainability issues while ensuring full feature parity with the original script and adding the new two-step email threading, link rotation, email masking, and letter rotation functionalities.
