# 第10回 Webエンジニアリング
## 学籍番号
4724219
## URLとファイルの対応
export default function TodosPage() {
  return (
    <main>
      <h1>TODO</h1>
      <p>今後、TODOの一覧表示や追加・完了操作を実装するページである。</p>
    </main>
  );
}
## layoutとchildrenの 役割
import Link from "next/link";
export default function HomePage() { 
  return ( 
    <main> 
      <h1>Web Engineering TODO</h1> 
      <p>Next.jsでTODOアプリを少しずつ作る。</p> 
      <p>
        <Link href="/todos">TODO一覧へ</Link>
      </p> 
    </main> 
  ); 
}
## 3ページの動作確認
転送URLで /todos へ直接アクセスした際と、ナビゲーションリンクから /・/about・/todos を遷移した際に、共通レイアウトを維持したまま各 page.tsx の内容が表示されることを確認した。
