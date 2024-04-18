Welcome to the skillmap wiki!

```mermaid
C4Component
    title ITスキルマップ v0.1

    Container_Boundary(think, "思考方法") {
        Component(artofsolution, "顧客課題解決", "ライトついてますか", "メタ思考")
        Component(artofpresentaion, "技術者としてのプレゼンテーション", "ロジカルシンキング", "林さん")
        Component(artofhat, "6つの帽子思考法", "", "意識はするけど つかったことはない")
        Component(artofwateware, "リファクタリングウェットウェア", "脳ハック エンジニア向", "")
        Component(pragmaticprogrammer, "達人プログラマー", "", "")
        Component(sl, "サーバントリーダーシップ", "", "")
        Component(sl2, "ストレングスリーダーシップ", "リーダーの様々なスタイル", "")
        Component(toc, "ザ ゴール2", "制約理論 TOC", "")
        Component(xy, "企業の人間的側面", "X理論 Y理論", "")
        Component(teal, "ティール組織", "", "")
    }
    Container_Boundary(upstream, "上流工程等業務システムアプリケーションエンジニアスキル") {
        Component(req, "要件定義", "業務フロー分析,機能要件", "AS-IS分析、TO-BE設計")
        Component(basic, "基本(外部)設計", "ユースケース記述、UI設計, DDD, DBMS", "OOUI")
        Component(nonfunctionalreq, "非機能設計", "", "")
    }
    Container_Boundary(manage, "プロジェクト管理") {
        Component(cr, "クリティカルチェーン", "リソースネック,バッファー", "")
        Component(es, "見積手法", "3点", "")
        Component(js, "ジョエルのスケジューリング", "Joen On Software", "")
        Component(risk, "熊とワルツを", "デマルコ", "リスク管理")

    }
    Container_Boundary(modeling, "ドメインモデル/ICONIX 分析スキル") {
        Component(ddd, "業務（ドメイン）モデル設計", "UML", "")
        Component(uml, "UML", "クラス図、ユースケース図、シーケンス図、", "ステートマシン図、アクティビティ図..")
        Component(rdra, "RADRA", "", "一応。。")

	    Component(dbms, "データベース設計", "概念設計/論理設計/物理設計/性能")
        Component(iconix, "ICONIXプロセス", "ロバストネス図、シーケンス図")
		Component(microarc, "マイクロサービスアーキテクチャ", "サービス単位", "")
		Component(container, "コンテナ", "Docker/K8S","")
		Component(softwarearc, "ソフトウェアアーキテクチャ", "プロセス内部", "")
		
    }
    Container_Boundary(archetect, "アーキテクト、インフラ系") {
        Component(arch, "アーキテクチャ設計", "システム構成図", "全体")
        Component(cloud, "クラウド設計", "VPC/S3", "EC2/RDS")
        Component(linux, "Linuxシステム管理", "OS", "管理、操作、リソース設計")
		Component(network, "ネットワーク設計・管理", "OSI7層", "")
        Component(search, "情報検索", "検索システム設計", "")
        Component(nl, "自然言語処理", "伝統系、Bert/LLM系", "")
        Component(ml, "機械学習", "基本からDLまで", "")
    }



    Rel(artofsolution, ddd, "Uses")
    Rel(req, ddd, "Uses")
    Rel(basic, dbms, "Uses")
    Rel(nonfunctionalreq, dbms, "Uses")
    BiRel(iconix, ddd, "Uses")
    Rel(iconix, uml, "Uses")
	

    BiRel(arch, cloud, "Uses")
    BiRel(arch, linux, "Uses")
    BiRel(network, cloud, "Uses")


    BiRel(microarc, cloud, "Uses")
    BiRel(microarc, container, "Uses")
    BiRel(search, ml, "Uses")
    BiRel(ml, nl, "Uses")
    Rel(search, nl,  "Uses")
    Rel(xy, teal,  "Uses")




```
