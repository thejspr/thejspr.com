---
title: "Show Rails environment in Pry"
tags: ["rails"]
---

I believe that environment awareness is important. Especially when it comes to
your Rails environment and mocking around in a production setting. Hence, I
added the following lines to my Pry config (.pryrc) to have the prompt include the
current environment.

<!-- more -->

```ruby
if defined?(Rails)
  Pry.config.prompt = [proc { env }, "     | "]
end

def env
  Rails.env.production? ? "\e[1;31m#{Rails.env}\e[0m > " : "#{Rails.env} > "
end
```
