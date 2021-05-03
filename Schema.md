|  Schema Info | |   |   |   |
|---|---|---|---|---|
|  row |  |   |  |   |
| relations  |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |



n [:follower_id, :followee_id], unique: true
index on followee_id
follower_id references users