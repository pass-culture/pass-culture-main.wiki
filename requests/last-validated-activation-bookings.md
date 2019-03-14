```
SELECT
    "user".email as "activation validée par",
    booking.id as "id de réservation",
    transaction.issued_at as "date de validation"
FROM
    "user",
    transaction,
    activity,
    booking,
    stock,
    offer,
    thing
WHERE
    transaction.actor_id = "user".id
    AND activity.transaction_id = transaction.id
    AND cast(old_data->>'id' AS INT) = booking.id
    AND cast(changed_data->>'isUsed' as boolean) = true
    AND booking."stockId" = stock.id
    AND stock."offerId" = offer.id
    AND offer."thingId" = thing.id
    AND thing.type = 'ThingType.ACTIVATION'
ORDER BY activity.issued_at DESC
LIMIT 10
;
```