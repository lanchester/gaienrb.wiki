https://drive.google.com/file/d/0B5RYJCZrtxItN3JYX2dUUC1OMEk/view?usp=sharing

# 初めに

・振る舞い駆動開発を行う目的
ビジネス、コード、プロセスの全ての目的を達成するため。すなわち以下の3点を満たすことが重要である。

- システムが顧客の望むように動き、ユーザが期待するように動くこと。
- コードが他の人から見ても分かりやすく、リファクタリングが行いやすく修正しやすいこと。
- コードを書くプロセスにおいて早く適確に実装でき、信頼性が担保されていること。

・Red -> Green -> Refactor
テストコードを書いて先ず失敗させる、その後実装してテストをパスさせるように作って行く流れを体感することが必要。これに慣れると開発効率があがっていくので先ずトライしてみるといい。

・Outside-in Development
先ずScenarioとStepのテストを記述し、テストコードのRedを感じる、その後、Stepの実装・リファクタリングを行い、その後Scenario部分の実装・リファクタリングを行う。このプロセスで開発を進めて行くことを推奨している。

・使用していくツール
手始めに、Rspec/Capybara, 次にFactory Girl, Shoulda Matchers, DatabaseCleanerを使用する。

・Rspec/CapybaraをGemfileに追加

```ruby

group :development, :test do
	gem 'rspec-rails', '~> 3.0.1'
end

group :test do
	gem 'capybara', '~> 2.3.0'
end
```

```ruby
rails g rspec:install
```

・user_visits_homepage_specを追加する

```ruby
require "rails_helper"

feature "User visit homepage" do
  scenario "successfully" do
    visit root_path

    expect(page).to have_css 'h1', text: 'Todos'  
  end
end
```

・rakeでテストを実行→該当部分が赤く失敗することを確認する

```ruby
Finished in 0.00162 seconds (files took 5.09 seconds to load)
1 example, 1 failure

Failed examples:

rspec ./spec/features/user_visits_homepage_spec.rb:4 # User visit homepage successfully
```

・routeの追加

```ruby
Rails.application.routes.draw do
  root to: "todos#index"
end
```

・再度rakeでテストを実行→エラーの内容がコントローラー不足に変わっていることを確認

・controller（todos_controller）の追加

```ruby
class TodosController < ApplicationController
end
```


・再度rakeでテストを実行→エラーの内容がindexのアクション不足に変わっていることを確認

### このように、１つ１つのプロセスが不足していることをエラーから認識しRailに沿ってRed->Greenの流れを追って行くことがTDDの効用である。

...続く