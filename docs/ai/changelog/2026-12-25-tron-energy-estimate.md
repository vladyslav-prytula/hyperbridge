# TRON energy estimates simulate the message

Issue #1511.

`tesseract_tron::tx::estimate_transaction_energy` sends the message's calldata to
`triggerConstantContract` in the `data` field. It used to send it in `parameter` with an empty
`function_selector`. A TRON node ignores `parameter` in that case, so it simulated a call with no
calldata, and the CatFee order was sized for that call instead of the message.

The estimate is `energy_used` plus the 20% margin. `energy_used` already includes `energy_penalty`,
the extra energy of the dynamic energy model, so the two are no longer added together.
