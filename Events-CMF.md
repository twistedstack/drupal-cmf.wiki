# Events CMF

The Event CMF governs how Event content is created, edited, published, unpublished, and archived across the Drupal ecosystem.

## Scope

* A standardized Event content type with fields, metadata and taxonomy.
* Map Event Editor, Event Producer permissions for creation, editing, deleting and revision management.
* Content moderation workflow states and transitions (Draft, Published, and Archived).
* Dashboards for key stakeholders Event Editor, Event Producer and Content Manager.

### Core Components

| Component | Details |
| -- | -- |
| Content Type | Events `events` |
| Workflow | Draft → Review → Archived |
| Roles | Event Editor, Event Producer, Content Manager |

---

## Content Type: *Event*

The Event content type represents all official DAU events, sessions, and activities.

| Property | Value |
| -- | -- |
| Label | Events |
| Machine name | `events` |
| URL alias pattern | `/events/[node:title]` |
| Revisions | Enabled (default) |
| Published state | Unpublished (default) |

### Revisioning Rules

Track, view, and manage changes made to content items.

* Revision history (Drupal core revisions)
* Rollback functionality
* Editing a Published article generates a new Draft revision.
* Revision log messages are mandatory.

---

## Workflow

The Event Workflow defines a predictable lifecycle for all Event nodes.

### Workflow States

Draft → Published → Archived

| State | ID | Default | Pub |  |
| -- | -- | -- | -- | -- |
| Draft | `draft` | No | No | Content is created or and visible to the public. |
| Published | `published` | Yes | Yes | Content is live and publicly accessible. |
| Archived | `archived` | Yes | No | Content no longer active but preserved. |

### Workflow Transitions

Move content from Draft, Published and Archived states.

| Transition | ID | From | To | Notes |
| -- | -- | -- | -- | -- |
| Save Draft | `save_draft` | Draft | Daft | Save edits without changing state |
| Publish | `publish` | Draft | Published | Make content live |
| Revert to Draft | `rever_to_draft` | Published | Draft | Return content to draft |
| Archive | `archive` | Published | Archived | Mark content as end-of-life |
| Restore to Draft | `restore_to_draft` | Archived | Draft | Bring archived content back into draft |

All transitions automatically create new revisions, maintaining a full audit trail.

---

## Event Roles

Event Editor, Event Producer and Content Manager manage the full lifecycle. All roles can view Event content in all states unless otherwise noted.

### Event Editor

Owns content lifecycle up to publishing, but no end-of-life control.

* Create, save, edit `own` content
* View and revert `own` revisions

❌ Cannot delete content or revisions

❌ Cannot use *Archive* transition

❌ Cannot use *Restore* transition

### Event Producer

Event Producers manage Event content across the editorial workflow.

* Create, save, edit `any` content
* View, revert, `all` revisions
* Can archive event content

❌ Cannot delete content or revisions

❌ Cannot use *Restore* transition

### Program Manager

Content Managers oversee content quality and lifecycle without destructive delete or restore actions.

* Full permissions across `all` states and transitions
* Full permissions for add, edit and delete on `any` content.
* Full permissions for `all` states and transitions, including archive and restore.
* Can view, revert and delete `all` revisions.

### 

---

## Permissions

Content node and content moderation permissions.

### Node Permissions Matrix

Control access to content types.

| Node Permission | Event Editor | Event Producer | Content Manager |
| -- | -- | -- | -- |
| Create new content | ✅ Yes | ✅ Yes | ✅ Yes |
| Edit own content | ✅ Yes | ✅ Yes | ✅ Yes |
| Edit any content | ❌ No | ✅ Yes | ✅ Yes |
| Delete own content | ❌ No | ❌ No | ✅ Yes |
| Delete any content | ❌ No | ❌ No | ✅ Yes |
| View revisions | ✅ Yes | ✅ Yes | ✅ Yes |
| Revert revisions | ✅ Yes | ✅ Yes | ✅ Yes |
| Delete revisions | ❌ No | ❌ No | ✅ Yes |

### Content Moderation Matrix

Control access to transitions between content moderation states.

| Transitions | Event Editor | Event Producer | Content Manager |
| -- | -- | -- | -- |
| *Save Draft* | ✅ Yes | ✅ Yes | ✅ Yes |
| *Publish* | ✅ Yes | ✅ Yes | ✅ Yes |
| *Revert to Draft* | ✅ Yes | ✅ Yes | ✅ Yes |
| *Archive Published* | ❌ No | ✅ Yes | ✅ Yes |
| *Restore Archived* | ❌ No | ❌ No | ❌ No |

---

## Administrative Dashboards and Views

Custom views to manage content lifecycle efficiently.

| Dashboard Workbench | Purpose | Audience |
| -- | -- | -- |
| `/admin/workbench/events` | Events Overview |  |
| `/admin/workbench/events/editor` | Event Editor Overview |  |
| `/admin/workbench/events/producer` | Event Producer Overview |  |
| `/admin/workbench/events/manager` | Content Manager Overview |  |

---

## Resources

## Metadata
- URL: [https://linear.app/drupalstack/issue/DRU-191/events-cmf](https://linear.app/drupalstack/issue/DRU-191/events-cmf)
- Identifier: DRU-191
- Status: Backlog
- Priority: No priority
- Assignee: Kelly Rock
- Created: 2026-02-23T23:23:33.038Z
- Updated: 2026-02-25T17:02:04.668Z

## Sub-issues

- [DRU-198 Event Roles Revised](https://linear.app/drupalstack/issue/DRU-198/event-roles-revised)