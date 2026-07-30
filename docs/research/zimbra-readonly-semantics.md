# Zimbra read-only command semantics

## Decision

The laboratory runs Zimbra `9.0.0.GA.4200046.UBUNTU20.64` FOSS on Ubuntu
20.04. The production registry may use the long-form provisioning getters
below. Mailbox getters are candidates only after a non-empty-fixture
side-effect test and an explicit policy decision about Zimbra's operational
mailbox-access metadata. Two commands are not candidates:

- `zmmailbox getMessage` **must be denied**. The first-party CLI implementation
  sets `markRead` to `true` before issuing `GetMsg`; it can change an unread
  message's flags.
- `zmprov getMailboxInfo` and `gmi` **must be denied**. The server handler calls
  `MailboxManager.getMailboxByAccount(account)`, whose default fetch mode is
  `AUTOCREATE`.

Short aliases are excluded even where their long-form counterpart is a
candidate. They add ambiguity without adding capability.

## Evidence

The laboratory's installed `zmmailbox help` lists the getter and mutator
families separately and documents `search`'s result limit as 1–1000. The same
command surface appears in Zimbra's
[official CLI documentation](https://wiki.zimbra.com/wiki/Zmmailbox).
The pinned first-party source registers the long-form getters in
[`ZMailboxUtil`](https://github.com/Zimbra/zm-mailbox/blob/1f4a397d89fc873bd231ba116ad3cb6e28b70bf7/store/src/java/com/zimbra/cs/zclient/ZMailboxUtil.java#L417-L434).

More importantly, implementation evidence distinguishes names that merely
look read-only from calls that actually are:

- `search` constructs bounded `ZSearchParams` and calls `mMbox.search(...)`;
  its CLI path does not call a flag-modification operation
  ([source](https://github.com/Zimbra/zm-mailbox/blob/1f4a397d89fc873bd231ba116ad3cb6e28b70bf7/store/src/java/com/zimbra/cs/zclient/ZMailboxUtil.java#L2102-L2118)).
- `getMessage` explicitly calls `params.setMarkRead(true)`
  ([source](https://github.com/Zimbra/zm-mailbox/blob/1f4a397d89fc873bd231ba116ad3cb6e28b70bf7/store/src/java/com/zimbra/cs/zclient/ZMailboxUtil.java#L2672-L2677)).
- `getMailboxInfo` delegates to the admin `GetMailbox` SOAP handler
  ([CLI source](https://github.com/Zimbra/zm-mailbox/blob/1f4a397d89fc873bd231ba116ad3cb6e28b70bf7/store/src/java/com/zimbra/cs/account/ProvUtil.java#L1962-L1969)).
  That handler calls `getMailboxByAccount(account)`
  ([server source](https://github.com/Zimbra/zm-mailbox/blob/1f4a397d89fc873bd231ba116ad3cb6e28b70bf7/store/src/java/com/zimbra/cs/service/admin/GetMailbox.java#L68-L80)),
  and `MailboxManager` documents and implements that overload with
  `FetchMode.AUTOCREATE`
  ([source](https://github.com/Zimbra/zm-mailbox/blob/1f4a397d89fc873bd231ba116ad3cb6e28b70bf7/store/src/java/com/zimbra/cs/mailbox/MailboxManager.java#L227-L240)).

The official search grammar defines `is:anywhere` as the flag that includes
all local folders, including spam and trash; it does not imply mounted folders.
`in:` instead names a folder
([official search documentation](https://wiki.zimbra.com/wiki/Zimbra_Web_Client_Search_Tips)).

## Laboratory observation

No fixture or Zimbra data was created, deleted, or modified for this research.
Tests used an already-existing, empty mailbox. Credentials were supplied only
to an interactive SSH prompt and were not stored or echoed.

Before and after the candidate commands, three independent snapshots were
hashed:

| Snapshot | Before | After | Result |
| --- | --- | --- | --- |
| Selected LDAP account attributes | `0a3327b6…9807f` | `0a3327b6…9807f` | unchanged |
| All `mail_item` content/metadata rows | `5f946c4c…b1bbb` | `5f946c4c…b1bbb` | unchanged |
| Full `mailbox` row, including operational access fields | `b338928b…cd8e` | `2ad454e8…3804` | changed |

All of these long-form commands exited successfully against the existing empty
mailbox:

```text
zmprov getAccount <account> <selected-attributes...>
zmprov getAccountMembership <account>
zmprov getCos default zimbraMailQuota
zmprov getQuotaUsage <server>

zmmailbox -z -m <account> getAllFolders
zmmailbox -z -m <account> getFolder /Inbox
zmmailbox -z -m <account> getFolderGrant /Inbox
zmmailbox -z -m <account> getMailboxSize
zmmailbox -z -m <account> getAllTags
zmmailbox -z -m <account> getFilterRules
zmmailbox -z -m <account> getOutgoingFilterRules
zmmailbox -z -m <account> getIdentities
zmmailbox -z -m <account> getSignatures
zmmailbox -z -m <account> search --types message --limit 25 is:anywhere
```

The changed `mailbox` digest was not isolated to a specific column in this
session. It is consistent with an operational SOAP-access field, but that is an
inference, not a completed finding. Therefore this run proves that the selected
LDAP state and every `mail_item` row stayed unchanged; it does **not** prove
that the SOAP getters perform zero database writes.

The search semantics were directly distinguished:

```text
search --types message --limit 25 is:anywhere
    -> zero results, successful

search --types message --limit 25 in:anywhere
    -> mail.NO_SUCH_FOLDER: //anywhere
```

Consequently ZimScope must build the all-folder clause as `is:anywhere`; it
must never substitute `in:anywhere`.

## Registry disposition

| Command | Disposition | Reason |
| --- | --- | --- |
| `zmprov getAccount` with an attribute allowlist | allow | LDAP snapshot unchanged; does not request a mailbox |
| `zmprov getAccountMembership` | allow | getter succeeded; account state unchanged |
| `zmprov getCos` with an attribute allowlist | allow | getter succeeded |
| `zmprov getQuotaUsage` | allow | getter succeeded |
| `zmmailbox getAllFolders` | pending | empty-mailbox item state unchanged; non-empty and mailbox-row delta still require resolution |
| `zmmailbox getFolder` | pending | same |
| `zmmailbox getFolderGrant` | pending | same |
| `zmmailbox getMailboxSize` | pending | same |
| `zmmailbox getAllTags` | pending | same |
| `zmmailbox getFilterRules` | pending | same |
| `zmmailbox getOutgoingFilterRules` | pending | same |
| `zmmailbox getIdentities` | pending | same |
| `zmmailbox getSignatures` | pending | same |
| `zmmailbox search` with `--types message`, bounded `--limit`, and one query argument | pending | source path is read-only, but unread/non-empty state was unavailable |
| `zmmailbox getMessage` | deny | CLI forces `markRead=true` |
| `zmprov getMailboxInfo`, `gmi` | deny | server path auto-creates a missing mailbox |
| every short alias | deny | long-form-only registry policy |

## Required follow-up

1. Create fixtures only in the integration fixture layer, including at least
   one unread message and one account with no mailbox row.
2. Repeat each pending command with per-column mailbox snapshots, non-empty
   folder/message counts, flags, folder IDs, grants, filters, identities,
   signatures, blob metadata, and store mtimes/checksums.
3. Decide whether a documented operational access timestamp is an expected
   read-side effect. If the policy requires byte-for-byte database immutability,
   do not use the SOAP-backed `zmmailbox` candidates.
4. Find or implement a message-detail transport whose request explicitly sets
   `markRead=false`; do not wrap the existing CLI `getMessage`.
5. Do not invoke any mailbox SOAP command for an account whose mailbox
   existence has not already been established through a verified non-creating
   read path. `getAccount` can safely show account attributes, but it does not
   prove that a mailbox row exists.

