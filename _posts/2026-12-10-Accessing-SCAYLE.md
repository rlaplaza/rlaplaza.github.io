---
title: Accessing the RES SCAYLE Supercomputer
image: images/post-tutorial.jpg
author: rlaplaza
tags: tutorial, guidelines, hpc, ssh, scayle
---

# Accessing the RES SCAYLE Supercomputer

SCAYLE is the RES supercomputer. This guide takes you from activating your account to logging in. If you are new to terminals or SSH, start with [Linux and MobaXterm for bachelor students](/2026/11/03/Linux-and-MobaXterm.html). For another example of working on an HPC system, see [Using Agustina](/2025/08/01/Using-agustina.html).

{%
  include tutorial-nav.html
  prereq="/2026/11/03/Linux-and-MobaXterm.html"
  peer="/2025/08/01/Using-agustina.html"
%}

## 1. Activate your RES account

Look for an email titled **“Acceso a nodo de la RES _ Access to RES node”**. It contains instructions to create an account in [Vinz](https://vinz.scayle.es/), the RES login system. Your RES username will look like `resXXXXXXXX`.

If you have not received the email, or cannot create your Vinz account, let the person who arranged your RES access know before continuing.

## 2. Register a public SSH key

After activating your Vinz account, follow the RES [system access instructions](https://apps.scayle.es/manual/es/hpc/acceso-al-sistema/), including the section **“Transferencia de la clave pública generada a Caléndula”**. The manual gives the current key-generation process and the exact email address, subject, and body to use. Copy that email format exactly; it is processed automatically.

The public-key line you email must end with:

`== ecdsa-key-YYYYMMDD`

Replace `YYYYMMDD` with the date you send the email, in year-month-day order with no separators (for example, `20261210`). If your generated key has a different comment, edit the comment at the end of the public-key line to match; do not change the encoded key data.

Send only the **public** key (the file ending in `.pub`), never your private key. Repeat the registration process for each public key you need to use from another machine or service.

## 3. Log in to SCAYLE

Once your key has been authorized, connect to the SCAYLE login node using SSH or PuTTY. Use your RES username (`resXXXXXXXX`) and Vinz password. The [RES system access manual](https://apps.scayle.es/manual/es/hpc/acceso-al-sistema/) has the login hostname and client-specific setup.

If you need help with SSH, see the [SSH section of the Linux and MobaXterm guide](/2026/11/03/Linux-and-MobaXterm.html#phone-another-computer-with-ssh). It uses Agustina as its example, so use the SCAYLE hostname and account details from the RES manual here.

## 4. Use SCRATCH carefully

There is plenty of space in the shared SCRATCH filesystem at `/scratch/iiq1`, which is intended for large working files. Treat it as temporary storage:

- Files in SCRATCH are **not backed up**.
- An automatic cleanup process may remove files that have not been accessed for more than **45 days**.
- You are responsible for deleting files when they are no longer needed.

Keep another copy of anything important in a backed-up location. Do not use SCRATCH as the only copy of data you need to keep.

## Next steps

The lab's [utility_scripts repository](https://github.com/rlaplaza-lab/utility_scripts) contains scripts for submitting calculations. This guide covers account setup and logging in; calculation submission and the VASP workflow will be covered separately.
