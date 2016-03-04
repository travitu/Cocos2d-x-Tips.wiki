Welcome to the Cocos2d-x-Tips wiki!

## 表示しているシーンを破棄して遷移する方法
```C++  
Director::getInstance()>replaceScene(NextScene::createScene());
```
## トランジションアニメーション付きで遷移する方法（左→右）
```C++
Director::getInstance()->replaceScene(TransitionSlideInR::create(0.5f, NextScene::createScene()));
```
## トランジションアニメーション付きで遷移する方法（左←右）
```C++
Director::getInstance()->replaceScene(TransitionSlideInL::create(0.5f, NextScene::createScene()));
```