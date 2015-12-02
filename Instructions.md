## Set vars
```bash
cp env.example .env
vi .env
```

## Use ruby > 2.0
```bash
rbenv local 2.0.0-p247
bundle install
```

## Setup DB
```bash
bundle exec rake db:migrate
```

## Test
```bash
bundle exec thor projects:list
bundle exec rake spec
```