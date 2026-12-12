# Test Cases

## Task
- task-id: TASK-works-fixed-count-20261211-one-follow-up-question-1min

## Must Check
- [ ] baseのMarkdownは40件、対象追加後は41件。
- [ ] 最初のtest:worksは35件中34 pass/1 fail。唯一の失敗がexpected 40 / actual 41。
- [ ] 提案と実差分がtest名40→41、assert値40→41の2行だけ。
- [ ] guardと全件loopは変更されない。
- [ ] 修正後はnpm run test:worksが35/35 passし、Markdown件数41を確認する。
- [ ] 対象のpublished:falseを維持する。

## Manual Checks
- [ ] git diff -- scripts/work-import.test.mjsで188行と190行だけ変更されたことを確認。
- [ ] 他の失敗が出た場合は修正せず停止する。

## Out Of Scope
- 固定件数40/実測41以外の修正、Works previewや公開変更。追補テスト合格後に親タスクへ戻って行う。
