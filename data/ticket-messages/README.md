# The client's ticket messages (Week 4)

Made-up data for the course's fictional logistics client. No real person, address, order or company appears in it.

| File | What it is |
| --- | --- |
| `ticket_messages.csv` | 3,197 support tickets, 1 January to 31 October 2026: `ticket_id`, `opened_at`, `channel`, `customer_id`, `message`, `category` (address, billing, damaged, late, tracking), `urgent` (1 or 0), and the true `order_number`, `street`, `town` and `postcode` of the message, blank where it has none. |
| `ticket_messages_november.csv` | 526 tickets of November 2026: the messages only, with no category, no urgent mark and no true values. The answers were held back until the week's models were compared on Friday. |
| `ticket_messages_november_labels.csv` | November's answers, published on Friday 4 December 2026 after the course's models were scored once: `ticket_id`, `category`, `urgent`, and the true `order_number`, `street`, `town` and `postcode`. |
| `course_november_predictions.csv` | The course's saved answers for the 526 November tickets: a chance of urgent from counted words, the LSTM, BERT and the frozen BERT, and a 1, 0 or -1 (a reply that was neither word) from three LLM rows. It holds no answer key. |
| `glove_tickets_50d.csv` | GloVe word vectors, 50 numbers a word, for 3,438 words: the 2,000 most frequent words of the GloVe file and every word of the ticket messages that GloVe has a vector for. Rounded to 4 places. |

The messages were written by a language model (`deepseek/deepseek-v4.1-flash-1017`, through OpenRouter) from specifications drawn by code: the category, the urgent mark, the order number and the address were decided first and the model wrote the sentences. They are the course's own and may be reused under this repository's licence.

**GloVe.** `glove_tickets_50d.csv` is a cut of *GloVe: Global Vectors for Word Representation* by Jeffrey Pennington, Richard Socher and Christopher D. Manning (Stanford NLP Group, 2014), the 6-billion-token, 50-dimension set trained on Wikipedia 2014 and Gigaword 5. The pre-trained vectors are made available under the Public Domain Dedication and License v1.0 (https://opendatacommons.org/licenses/pddl/1-0/), as stated in the Stanford NLP group's repository, https://github.com/stanfordnlp/GloVe. Changed here: 3,438 of the 400,000 words kept, values rounded to 4 decimal places, written as CSV.
