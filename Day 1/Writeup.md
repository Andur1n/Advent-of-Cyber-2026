# Day 1 –  Who's Home? - Active Directory and Event viewer

## 🎯 Objectives

Based on clues within Active Directory and Event Viewer we need to find the malicious user.
---

## 🖥️ Environment

- **Platform:** TryHackMe  
- **Tools used:** ElfOS, Active Directory and Event Viewer.
---

## 🔍 Approach

We got a version of Windows (ElfOS) that we boot up which is giving us access to their company notes, Active Directory and Event Viewer.

First we check out the company notes. This confirms who the legitimate employees are and confirms that Vihari is the employee of the month answering question 1. It then also confirms there as well that Buzz is our new Intern answering question 2.

We then need to find the Imposter's account. From the process of deduction and the last 2 questions it leaves us with 2 names that could be malicious `betti_user` and `holly`. 

When we then check event viewer we find that on 29-11-2026 an account was created with the `administrator` account which the notice board only told us to use in emergencies.

```
A user account was created.

Subject:
	Account Name:		Administrator

New Account:
	Account Name:		betti_user
```

Immediately after the account signs in which is extremely suspicious also considering this is an administrator account.

```
An account was successfully logged on.

Logon Information:
	Logon Type:		10 (Remote)

New Logon:
	Account Name:		betti_user
```
Disabling the account reveals the flag and completes the task.

---

## ⚠️ Challenges

No direct challenge as this is what I do frequently for my current role. All good considering it's the first day of AoC.

---

## 🚩 Flags

- THM{b3tt1_d4ngs_l0ck3d_0ut}

---

## 💭 Further Thoughts

Lovely little room to start AoC 2026 with. Definitely feel it's great for new people to get a first interaction with AD considering this can be hard if you don't work in IT.
