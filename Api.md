The template of the petitions are:

base_url:port/action?params

| Action            | Params                           | Response       | Error | Additional info |
|-------------------|----------------------------------|----------------|-------|-----------------|
| transaction       | addressTo string, amount float64 | hash           |       |                 |
| check-transaction | hash                             | json struct    |       |                 |
| balance           | address string                   | amount float64 |       | Optional parameter, the default address it's the actual wallet address |
| chain             | nblocks int                      | json struct    |       |                 |