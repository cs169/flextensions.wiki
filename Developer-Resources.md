## Test Commands

| Test Type | Command |
|-----------|---------|
| RSpec Tests (no a11y) | `bundle exec rspec --tag '~a11y'` |
| Cucumber Tests (no a11y) | `bundle exec cucumber --tags 'not @a11y and not @skip'` |
| All Regular Tests | `bundle exec rspec --tag '~a11y' && bundle exec cucumber --tags 'not @a11y and not @skip'` |
| Accessibility Tests (RSpec) | `bundle exec rspec --tag a11y` |
| Accessibility Tests (Cucumber) | `bundle exec cucumber --tags @a11y` |
| All Tests (including a11y) | `bundle exec rspec && bundle exec cucumber --tags 'not @skip'` |
| Lint Code (RuboCop) | `bundle exec rubocop` |
| Auto-fix Lint Issues | `bundle exec rubocop -A` |
| Validate Swagger API | `npx @redocly/cli lint app/assets/swagger/swagger.json --extends=minimal` |

## Test Tags

| Tag | Description |
|-----|-------------|
| `@javascript` | Tests requiring JS execution in browser (uses Selenium/headless browser) |
| `@a11y` | Accessibility tests using axe-core to verify WCAG compliance |
| `@skip` | Temporarily skipped tests (known failures) |
| `@wip` | Work In Progress tests still under development |


## Tips

- Use `~` (RSpec) or `not` (Cucumber) to exclude tags
- Combine tags in Cucumber with `and`/`or`: `--tags '@javascript and not @skip'`
- Run accessibility tests separately (slower, may need special setup)
- CI environments need special config for JS-dependent tests


## Conventions

### 1. Testing convention css selector - 
```<a class="nav-link testid-username" href="#"> Tashrique </a>``` 

Notice the ```testid-username```We will be using this style in **class** to grab elements from DOM to test. 

Please don't remove any class that starts with ```testid-```


