
 * [Configure custom banned passwords for Microsoft Entra password protection](https://learn.microsoft.com/en-us/entra/identity/authentication/tutorial-configure-custom-password-protection)
 * [Custom banned password list](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-password-ban-bad#custom-banned-password-list)

Users often create passwords that use common local words such as a school, sports team, or famous person. These passwords are easy to guess, and weak against **dictionary-based attacks**. To enforce strong passwords in your organization, the Microsoft Entra **custom banned password list** lets you add specific strings to evaluate and block. A password change request fails if there's a match in the custom banned password list.

When a user or administrator tries to change or reset their credentials, the desired password is checked against the list of banned passwords. The password change request fails if there's a match in the global banned password list. You can't edit this default global banned password list.

 * Brand names
 * Product names
 * Locations, such as company headquarters
 * Company-specific internal terms
 * Abbreviations that have specific company meaning
 * Months and weekdays with your company's local languages

When a user attempts to reset a password to something that's on the global or custom banned password list, they see one of the following error messages:

#### BRUTE-FORCE PROTECTION <sup>OWSAP Foundation[`Brute Force Attack`](https://owasp.org/www-community/attacks/Brute_force_attack), [WSTG - v4.2](https://owasp.org/www-project-web-security-testing-guide/v42/4-Web_Application_Security_Testing/04-Authentication_Testing/03-Testing_for_Weak_Lock_Out_Mechanism)</sup>

 * **Brute-force protection** prevents attackers from guessing login credentials using trial-and-error.
 * **Brute-force attacks** involve trying many username-password combinations to gain unauthorized access.
 * Common protection methods include:
    * **Limiting login attempts** (e.g., `locking account or delaying after 3 failed tries`).
    * Implementing `CAPTCHA` to block automated bots.
 * These measures enhance login security and protect user accounts from unauthorized access.

| Profile page, select Change password | Error messages |
| :-- | :-- |
| <img width="500" height="526" alt="image" src="https://github.com/user-attachments/assets/a1af30ff-4ae2-4e9c-bb7e-53cd64e02fbd" /> | > _`Unfortunately, your password contains a word, phrase, or pattern that makes your password easily guessable. Please try again with a different password.`_<br/> > _`Unfortunately, you can't use that password because it contains words or characters that have been blocked by your administrator. Please try again with a different password.`_<br/> > _`Authentication Failed`_<br/> > _`Invalid Credentials`_ |



