# DeaRMailer V.6.0.0.6 - Enhanced Edition

This is an enhanced version of the DeaRMailer script, incorporating several improvements, bug fixes, and new features for advanced email sending capabilities.

## Key Features:

*   **Two-Step Email Thread System**: Sends an initial plain-text email followed by an HTML reply to create a conversation thread.
*   **Random Link Rotation**: Automatically substitutes `{link}` tags in your email content with a random URL from `link.txt`.
*   **Email Masking**: Use the `{masked_email}` tag to display a masked version of the recipient's email (e.g., `ja*******83@comsand.com`).
*   **Letter Rotation**: The `letter_file` can now be a directory, allowing the script to randomly select an HTML template for the follow-up email.
*   **Robust MX Resolution**: Improved logic for direct MX sending without SMTP, ensuring reliable mail server discovery.
*   **Enhanced Error Handling**: More graceful handling of network and file-related errors.
*   **Thread Safety**: Optimized for multi-threaded operations with proper locking mechanisms.
*   **Bypassed Keycode Check**: The license key check has been disabled for easier deployment and testing.

## Setup and Installation:

1.  **Place Files**: Ensure the following files are in the same directory:
    *   `send.py` (the main script)
    *   `setup.ini` (configuration file)
    *   `leads.txt` (list of recipient email addresses)
    *   `plain.txt` (templates for the first plain-text email body)
    *   `subject.txt` (templates for the first plain-text email subject)
    *   `formal.txt` (list of formal 'From' addresses)
    *   `link.txt` (list of links for the `{link}` tag)
    *   `letter.html` (or a directory containing multiple HTML files for letter rotation)
    *   `message.html` (if used for other purposes)
    *   `print.html` (if using the screenshot feature)
    *   `smtp.txt` (if `loadsmtp` is set to `True` in `setup.ini`)

2.  **Install Dependencies**: Open your terminal or command prompt and run the following command to install all required Python packages:

    ```bash
    python3.11 -m pip install --upgrade pip && python3.11 -m pip install html2image colorama dnspython tld requests python-dateutil
    ```

## Configuration (`setup.ini`):

Below are the key sections and options in `setup.ini` that you might need to adjust:

### `[TOKEN]`
*   `token`: Your license token (currently bypassed for deployment).

### `[SMTP]`
*   `loadsmtp`: Set to `True` if you want to use `smtp.txt` for rotating SMTP servers, `False` to use the `smtpserv` and `port` settings directly.
*   `smtpserv`: The SMTP server address. Use `{mx}` for direct MX sending (no SMTP server required).
*   `port`: The SMTP port (e.g., `25`, `465`, `587`).
*   `username`, `password`: SMTP authentication credentials (if `authy` is `True`).
*   `fromemail`: The email address to appear as the sender.
*   `secure`: Set to `True` for SSL/TLS connections.
*   `authy`: Set to `True` if your SMTP server requires authentication.
*   `priority`: Email priority (`normal` or `high`).

### `[SEND INFO]`
*   `name`: The display name of the sender (supports dynamic tags).

### `[OPTION]`
*   `leads`: Path to your `leads.txt` file.
*   `thread`: Number of concurrent email sending threads.
*   `UsePause`, `PauseForSecs`, `AfterSendEmail`: Control pausing between sending batches.
*   `useredirect`, `403domain`: Settings for link redirection.
*   `IgnoreEmail`, `IGNList`, `IGType`: Settings for filtering recipient emails.

### `[MAIN]` (New/Updated Options)
*   `plain_file`: Path to the file containing plain-text email bodies for Step 1.
*   `subject_file`: Path to the file containing subjects for Step 1.
*   `formal_file`: Path to the file containing formal 'From' addresses.
*   `letter_file`: Path to the HTML file for the Step 2 follow-up email. Can also be a **directory** containing multiple HTML files for random rotation.
*   `delay_between_steps`: Delay in seconds between Step 1 and Step 2 of the email thread.
*   `use_formal_from`: Set to `True` to use a random 'From' address from `formal.txt`.
*   `link_file`: Path to the file containing links for the `{link}` tag.

## Dynamic Tags:

The script supports various dynamic tags that are replaced with recipient-specific or random data:

*   `{email}`: Recipient's email address.
*   `{masked_email}`: Masked recipient's email (e.g., `ja*******83@comsand.com`).
*   `{year}`, `{date}`, `{time}`, `{dayoftheweek}`, `{monthoftheyear}`: Date and time information.
*   `{random}`, `{number}`, `{secs}`: Random strings and numbers.
*   `{mename}`: Capitalized username from the email.
*   `{frmsite}`, `{domain}`: Domain information from the email.
*   `{comapnyname}`, `{companyname}`: Company name derived from the email domain.
*   `{base64email}`, `{hexemail}`: Base64 or hex encoded email.
*   `{link}`: A random link from `link.txt`.
*   `{number(X)}`, `{random(X)}`, `{date(X)}`: Dynamic length random numbers/strings or date offsets.
*   `base64{X}`, `urlencode(X)`, `linkbind{X}`: Advanced encoding and link binding.

## Running the Script:

```bash
python3.11 send.py
```

## Troubleshooting:

*   **`ModuleNotFoundError`**: Ensure all dependencies are installed using the `pip install` command above.
*   **`[Errno -2] Name or service not known`**: This indicates a DNS resolution issue. Ensure your VPS has proper DNS configuration and that the target domain's MX records are valid. The script now includes robust MX lookup logic.
*   **`Invalid KEY`**: This has been bypassed in this version, so you should not encounter it. If you do, ensure you are using the latest `send.py`.

For any further issues, please refer to the `change_report.md` for detailed modifications.
