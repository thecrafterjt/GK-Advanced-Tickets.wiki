# Privacy Policy for GK Advanced Tickets
**Deutsche Version:** [privacy‐policy‐deu](https://github.com/thecrafterjt/GK-Advanced-Tickets/wiki/privacy%E2%80%90policy%E2%80%90deu)

**Last Updated:** 2026/08/07 [V1.1]

This Privacy Policy explains how GK Advanced Tickets ("the Bot") collects, uses, stores, and protects your data when you interact with it on the Discord platform. 

We are committed to protecting your privacy. This document is explicitly designed to transparently detail our required use of Discord's **Message Content Intent** and how we secure the sensitive data we process.

## 1. Information We Collect

To function as a fully featured ticket management system, the Bot must interact with users and process specific information from the Discord API. 

### A. Message Content
The Bot specifically requires the **Message Content Intent** to function. **The Bot only reads, processes, and evaluates message content within designated ticket channels.** 

When interacting within an open ticket, the Bot collects:
*   **Message Text:** The textual content of messages sent to communicate with server staff.
*   **Attachments & Media:** Images, documents, or other files attached to messages within the ticket.
*   **Embeds:** Rich media or links embedded within the ticket channel.

*Crucial Note: The Bot does NOT read, process, evaluate, or store message content in general server channels outside of actively designated support tickets.*

### B. User and Server Data
We collect standard Discord data necessary to identify users, manage permissions, and link tickets to the correct individuals:
*   Discord User IDs, Usernames, and Nicknames.
*   User Avatar URLs.
*   Discord Server (Guild) IDs and Channel IDs.
*   Roles assigned to users (to verify staff/admin permissions).

### C. Configuration Data
Data provided by server administrators to configure the bot, such as tag names, category names, footer text, auto-response regex, and welcome messages.

## 2. How We Use Your Information

We exclusively use the collected data to provide and maintain the ticket bot service. **We do not sell data, nor do we share it with third parties for marketing or advertising.**

*   **Facilitating Support:** Message content is actively processed to relay information between standard users and server support staff within a private ticket environment.
*   **Creating Transcripts & Archives:** When a ticket is closed, server administrators have the option to generate a transcript (archive) of the ticket. The Bot uses the collected message content, usernames, and attachments to generate this historical record strictly for the server staff's reference, staff training, evidence, and dispute resolution.
*   **System Operation:** User IDs and Guild IDs are used to track ticket ownership and prevent abuse (such as enforcing ticket creation cooldowns and limits).

## 3. Data Storage and Security

We take data security extremely seriously, especially regarding private conversations that occur in support tickets. 

**All sensitive user data, critically including archived message content, is strictly encrypted at rest.** (The data is encrypted while it’s stored on physical media).

When a ticket is archived and saved to our database, the following data points are encrypted using industry-standard encryption protocols (AES-256) before they are ever written to the disk:
*   **Archived Message Content** (the actual text and links of the messages).
*   Archived Channel Names, Role Names, and Usernames.
*   Ticket Topics and user-provided answers to ticket setup questions.
*   Feedback comments left by users.

This encryption-at-rest architecture guarantees that in the highly unlikely event of a database breach, your private message content and personally identifiable ticket data remain completely unreadable to unauthorized parties. 

*(Note: Public configuration data provided by server admins, such as category names or generic bot settings, is not encrypted as it is not considered sensitive end-user data and requires frequent, high-speed access.)*

## 4. Data Retention

*   **Active Tickets:** Message content is cached dynamically while a ticket is open to facilitate seamless communication.
*   **Archived Tickets:** If a server administrator archives a ticket, the encrypted transcript is stored in our database. This data is retained indefinitely or until the Discord server administrators choose to delete the archive, or upon a valid user deletion request. 
*   **Uninstalled Bots:** If the Bot is removed from a server, server administrators can request a complete wipe of their server's associated data.

## 5. Your Rights and Data Deletion

Under global privacy regulations and Discord's Developer Terms of Service, you have the right to access, modify, or completely delete your personal data. 

**Private Bot Exclusivity & Oversight**
Please note that this Bot is a private, unlisted application. It cannot be publicly invited to outside Discord servers. It operates exclusively on Discord servers where the bot developer (the GitHub repository owner) is an active staff member. 

Because of this direct administrative oversight and limited deployment scope, exercising your data rights is straightforward and handled locally.

*   **Requesting Data or Deletion:** To request a copy of the data associated with your Discord User ID, or to request the permanent erasure of your encrypted message content and user data, you can do so directly within the server itself. 
*   **How to Submit:** Simply **open a new support ticket using the Bot** on the server where you wish to exercise your rights and state your request. Because the developer is an active member of the server's staff, your request will be seen and processed directly through that ticket.

If you have left the server or no longer share a mutual server with the Bot and need to submit a deletion request, you may also reach out directly via:
*   **Email:** management@triofilmt.de

## 6. Third-Party Services

We utilize select third-party services exclusively for hosting, database management, and operational infrastructure. We do not share your message content or personal data with these providers for their own use. 
*   **Hosting & Database:** Our bot and encrypted databases are hosted on secure infrastructure provided by ST-Hosting [NUXOA GmbH].

## 7. Contact Information

If you have any questions or concerns regarding this Privacy Policy or how your data is handled, please reach out to the developer directly:
*   **Discord Ticket:** Open a new support ticket using the Bot.
*   **Email:** management@triofilmt.de