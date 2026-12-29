# Intention-revealing names

The principle `review_domain` reviews by. It stands alone, so any skill that chooses or judges names can point here.

## The principle

The main driver for shaping a domain and its names is that they **reveal intention**, in the sense of Eric Evans's *Domain-Driven Design*: the Intention-Revealing Interfaces pattern, and the ubiquitous language the book is built on. Domain names should form constructs that say what is going on when read once, without reading the source and without a comment.

What follows from it:

- **Names get longer.** A method or attribute name whose meaning is obvious at once is worth its length. Not everything is one or two words; three or four are often better.
- **Sometimes the answer is a module.** A namespace that groups the functionality gives every name inside it a context, and each name then says only its own part.
- **A name that can't be found says something about the design.** A class doesn't have to carry every use case in its name. But if it can't be named so that it is clear what it does, it may have more than one responsibility.

## The test: read it once

A name is judged where it is used, not where it is defined. Take a line that uses it (a call, a condition, a query, a route, a column in a schema) and read it once, as someone who knows the business and has never seen this code:

- Can they say what happens, to what, and for what purpose?
- Can they use the thing without opening it: do they know what it returns or changes?
- Would the people who run the business call it that?
- Does the word mean the same thing on the next line and in the next file?

If the answer needs the source, a comment or the author, the name hasn't done its job.

```ruby
Reader.new(file).read                        # reads what, for whom, to get what?
BankStatementImport.new(file).transactions   # says it

order.process                                # does what to the order?
order.reserve_stock_and_request_payment      # says it, and shows the method does two things
```

Names are also judged together. The names of a feature are one vocabulary: the same kind of thing is named in the same way, and a sentence built from several of them (`subscription.renewals.awaiting_payment`) reads as a sentence.

## Weaknesses that recur

These come back again and again, most of all in code a model wrote. The first three are flagged by rule: a flagged name is either renamed or kept with a stated reason, never passed over.

**Vague names.** A word that names a role and no purpose. A class called `Reader` means everything and nothing: what is read, why, who reads it, what for? The same goes for `Manager`, `Handler`, `Processor`, `Helper`, `Util`, `Wrapper`, `Data`, `Info`, `Item`, `Object`, `Base`, `Common`, a `Service` with no purpose in its name, and for the verbs `process`, `handle`, `manage`, `run`, `perform`, `execute` and `do` when nothing around them says what happens.

**Overloaded words.** One word that carries several meanings. Example: `cut` used as a noun and as a verb, in three forms: the thing (`cuts`), the action (`cut`), the state (`cut?`, `cut_at`). No line with the word in it can be read without checking which one is meant. Many business words are both a noun and a verb (`order`, `charge`, `refund`, `import`, `report`, `match`, `schedule`), so the flag doesn't mean "rename": it means decide what the word is here, once, give its other uses their own words, and check that each line reads one way only. An overloaded word is often a concept that wants a module of its own, with the parts inside named for what each does.

**Names that need a comment.** If a comment, a look at the body or a question to the author is what makes the name clear, the name is missing what the comment says. This covers abbreviations, a flag whose true side isn't obvious, `type`, `kind`, `status`, `state` and `mode` with no subject, numbered names (`step2`), and `new`, `old`, `current`, `temp` and `legacy` with nothing to anchor them.

Also look for:

- **Two words for one concept.** `client`, `customer` and `account` for the same party. One concept, one word, everywhere.
- **The mechanism instead of the purpose.** `loop_over_rows`, `hash_for_view`, `user_list`, `json_step`: the name says how it works or what type it is, not what it is for.
- **A name that promises less or more than the thing does.** A `validate_…` that also saves, a `find_…` that creates, a getter that changes state.
- **Near-twins.** `invoice_data` beside `invoice_info`, `process` beside `process_all` beside `do_process`: nothing says how they differ.
- **A missing unit, moment or party.** `timeout`, `limit`, `date`, `user`: in seconds or minutes, sent or due, the author or the approver?

## What each kind of name has to say

- **Class or module**: what it is in the business, or what it does and to what. A role suffix is not a purpose.
- **Method**: its effect and purpose, not its means: a verb, its object and, where it matters, the condition or the other party (`refund_remaining_balance_to(customer)`).
- **Predicate, policy rule**: a statement that is true or false as read (`overdue?`, `cancellable_by?(user)`), with no negation in the name.
- **Attribute, column**: what the value is, with its unit, moment or party: `cancelled_at`, `approved_by`, `weight_in_grams`.
- **Collection, scope, query**: which ones: `invoices.awaiting_payment`.
- **Event**: what happened, in the past tense. **Job, command**: what it does.
- **Enum and state values**: they are names too, and they end up in data.
- **Names that cross a boundary**: tables and columns, API fields and endpoints, event and queue names, configuration keys, and the names a model sees (schema, tool and field names, the values it is asked to return, prompt variables). They are read by people and programs that never see the code, and they are the hardest to change later. For a language model the name is part of the prompt: it shapes what the model does, so it is chosen as wording, and changing it means measuring the result again.

## How long, and when a module helps

- **The further a name travels, the more it has to say on its own.** A block parameter that lives for three lines can be short. A public method, a table or an event can't.
- **A namespace is context, so names inside don't repeat it.** `Billing::Invoice`, not `Billing::BillingInvoice`. Inside `Subscriptions`, a `Renewal` no longer has to be a `SubscriptionRenewal`.
- **Several names that share a prefix, or one word doing many jobs, point to a missing module.** `cut_list`, `cut_point` and `cut_builder` are asking for a namespace that owns the concept.
- **Length is the price of meaning, not the goal.** A longer name that says no more (`InvoiceDataManagerService`) is worse than the short one.

## When no name fits

Say in one sentence what the class or method does. If the sentence needs "and" or "or", or the only honest name is a generic one, the problem isn't the name: there is more than one responsibility in it. Split along the responsibilities and name the parts; the parts are usually easy to name. The reverse also holds: a class that is one thing in the business gets that thing's name, and its methods say the use cases.

## What the principle doesn't override

- **The project's language.** What the project's glossary, its domain documents and the business call a thing is its name, even where you would have chosen another word. New names extend that language and stay consistent with it. When the business speaks another language than the code, the project's translation of each term is part of the language too.
- **Conventions of the framework and the project.** Suffixes such as `Controller`, `Job`, `Mailer` or `Policy`, or a project's own `…Service` or `…Query`, are convention and stay. The part in front of the suffix still has to say the purpose.
- **Technical code gets technical names**, as specific as domain names: `CsvBankStatementParser`, not `Parser`.
- **A rename has a cost.** Before code exists it is close to nothing; afterwards every layer that carries the name pays. A new name has to make the reader's work easier by more than the change costs. "I would have named it differently" is not a reason.
