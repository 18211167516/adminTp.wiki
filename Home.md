Welcome to the adminTp wiki!
案例
```
<?php
namespace app\admin\controller;
use app\admin\model\Rule;
use docParser\DocParser;
/**
 * 首页管理
 * @author baibai (很重要)
 *
 */
class Index extends Common
{

    public function _initialize ()
    {
        parent::_initialize();
    }
    /**
     * 首页
     * @access list （如果想让此控制器方法显示最侧列表需要此属性）
     * @return mixed
     */
    public function index (Rule $rule,DocParser $doc)
    {
        $menu_list = $rule->getAllClass($doc,'list');
        $this->assign('menu_list',$menu_list);
        return $this->fetch('index');
    }
 
}

```

