`{`
  `users {`
    `<id> {`
      `username,`
      `sticker_id,`
      `last_active,`
      `kudos,`
      `joined_date,`
      `profile_blurb,`
    `}`
    `active {`
     `id  `
    `}`
  `} `
  `stickers {`
    `<user_id>{`
      `id`
      `path`
      `name`
    `}`
  `}`
  `conversations {`
    `<id> {`
      `topic {`
        `id,`
        `name,`
        `description,`
        `author_id,`
        `author_nickname,`
        `is_resolved`
      `}`
      `messages {`
        `<id> {`
          `message,`
          `sender_id,`
          `timestamp,`
          `is_edited`
        `}`
      `}`
    `}`
  `} `
`}`