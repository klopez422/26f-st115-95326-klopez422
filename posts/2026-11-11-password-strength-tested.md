---
title: "Password Strength, Tested"
date: 2026-11-11
tags: [password security, brute force, hashing, salting, credential stuffing]
---

# Password Strength, Tested

## Introduction

Passwords are something that almost everyone uses every day. Whether we are logging into social media, checking our emails, or accessing our bank accounts, passwords help protect our personal information. Even though passwords are important, many people still use simple passwords that are easy to remember. The problem is that these passwords can also be easy for hackers to guess. My topic is password strength and how different passwords can affect someone's online security.

I chose this topic because cybersecurity is becoming more important as technology continues to grow. People store a lot of personal information online, and having a weak password can put that information at risk. For example, someone who uses the same password for multiple accounts could have several accounts exposed if one website experiences a data breach. Hackers can also use methods like brute-force attacks, where they try different password combinations until they find the correct one.

One important part of password security is understanding what actually makes a password strong. Some people think that adding a number or symbol automatically makes their password safe. However, a password can still be predictable even with those characters. Longer passwords that are unique and difficult to guess are usually better choices. Password managers can also help people create and store stronger passwords without having to memorize every single one.

Another part of this topic involves how websites protect passwords. Technologies like hashing and salting help prevent stored passwords from being easily exposed if someone gains access to a database. Hashing changes a password into a value that is not meant to be reversed, while salting adds random data during the hashing process. These methods are important because protecting passwords is not only the user's responsibility but also the responsibility of the websites storing them.

The main question I want to answer in this blog is: What makes a password strong, and how can different security methods help protect it from hackers? I plan to look at common password weaknesses, explain different types of attacks, and compare examples of weak and strong passwords. By the end of this project, I want readers to understand why password security matters and what they can do to better protect their online accounts.

Research Method

For the findings part of my project, I focused on researching what makes passwords strong and how different security methods protect online accounts. I used password security guidelines from the National Institute of Standards and Technology (NIST) and the OWASP Foundation to understand the most important factors.

My research focused on password length, predictable patterns, password reuse, brute-force attacks, credential stuffing, hashing, and salting. I chose these areas because they show how passwords become vulnerable and how people and websites can improve their security.

I organized my findings by comparing fictional password examples and explaining their strengths and weaknesses. These are research-based evaluations, not results from a password-cracking experiment.

Findings:

Password Example	Characteristics	Security Evaluation
password	Short and commonly used	Very weak because it is predictable
Password1!	Uses uppercase letters, a number, and a symbol	Weak because it follows a familiar pattern
BlueRiverCloudTrain	Longer password made from several words	Better length, but potentially predictable
Long randomly generated password	Long, unpredictable, and unique	Stronger against guessing attacks
Strong password reused across websites	Difficult to guess but used repeatedly	Risky because of credential stuffing

Explanation of Findings
One of the biggest things I learned is that adding numbers and special characters does not automatically make a password strong. A password such as Password1! may seem secure because it contains different types of characters, but attackers can still guess it by trying common patterns.

Another important finding is that password length and unpredictability matter. A longer password can make guessing attacks more difficult, especially when it is randomly generated and does not contain common patterns.

I also learned that password reuse is a major security problem. If someone uses the same password on multiple websites and one website experiences a data breach, attackers may try those stolen login details on other websites. This method is called credential stuffing.

Hashing and salting are important for protecting passwords stored by websites. Hashing transforms passwords into stored values, while adding a unique salt makes attacks using precomputed hashes less effective. Websites should use secure password-hashing algorithms to protect this information.

The main pattern I found is that strong password security requires more than one technique. Passwords should be long, unpredictable, and unique. Password managers and multifactor authentication can also help people protect their accounts.

Password Security Diagram
 
Review a password example-> Check password length-> Identify predictable patterns-> Check for password reuse-> Compare with security guidelines-> Explain security findings

Conclusion

After researching password strength, I learned that a password can look complicated without actually being secure. Common words with numbers or symbols added to them are not always strong passwords.

I also learned that protecting passwords is a shared responsibility between users and websites. Users should create unique passwords, while websites should use secure storage methods such as hashing and salting.

This project helped me better understand the importance of password security in cybersecurity. The biggest lesson I learned is that longer, unpredictable passwords and avoiding password reuse are important ways to keep personal information safe.

In the future, I would like to test fictional passwords using a password-strength checker and compare the results with what I learned from my research.

## References

1. National Institute of Standards and Technology (NIST). Digital Identity Guidelines.
   https://pages.nist.gov/800-63-4/sp800-63b.html

2. Cybersecurity and Infrastructure Security Agency (CISA). Cybersecurity Awareness Month Toolkit.
   https://www.cisa.gov/cybersecurity-awareness-month

3. OWASP Foundation. Password Storage Cheat Sheet.
   https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html

4. NIST. Digital Identity Guidelines Frequently Asked Questions.
   https://pages.nist.gov/800-63-4-Implementation-Resources/faqs/
