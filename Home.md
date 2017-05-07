# 关于DB引擎的一些说明

最近在开发一款游戏，在开发过程中为了实现一些功能，研究了一下前人的代码，此代码用到了一些技术点总结如下：

### 1.COM：更好的C++，自定义IUnknownEx接口，并提供接口查询和释放对象两个接口函数，代码如下：
>  interface IUnknownEx\
{\
	//释放对象\
	virtual VOID Release() = NULL;\
	//接口查询\
	virtual VOID * QueryInterface(REFGUID Guid, DWORD dwQueryVer) = NULL;\
};

自定义的类继承此接口，并在自己类中实现以上两个接口。

### ## 2.模板类：为批量创建组件提供了便利的方式，提供加载模块，获取接口函数，定义如下：
>template <typename IModeluInterface> class CTempldateHelper
宏定义：
//组件创建函数
#define DECLARE_CREATE_MODULE(OBJECT_NAME)																	\
extern "C" __declspec(dllexport) VOID * Create##OBJECT_NAME(REFGUID Guid, DWORD dwInterfaceVer)		\
{																											\
	C##OBJECT_NAME * p##OBJECT_NAME=NULL;																	\
	try																										\
	{																										\
		p##OBJECT_NAME=new C##OBJECT_NAME();																\
		if (p##OBJECT_NAME==NULL) throw TEXT("创建失败");													\
		VOID * pObject=p##OBJECT_NAME->QueryInterface(Guid,dwInterfaceVer);									\
		if (pObject==NULL) throw TEXT("接口查询失败");														\
		return pObject;																						\
	}																										\
	catch (...) {}																							\
	SafeDelete(p##OBJECT_NAME);																				\
	return NULL;																							\
}

组件辅助类宏
>#define DECLARE_MODULE_DYNAMIC(OBJECT_NAME)																	\
class C##OBJECT_NAME##Helper : public CTempldateHelper<I##OBJECT_NAME>										\
{																											\
public:																										\
	C##OBJECT_NAME##Helper() : CTempldateHelper<I##OBJECT_NAME>(IID_I##OBJECT_NAME,VER_I##OBJECT_NAME) { }	\
};

组件辅助类宏
>#define DECLARE_MODULE_HELPER(OBJECT_NAME,MODULE_DLL_NAME,CREATE_FUNCTION_NAME)								\
class C##OBJECT_NAME##Helper : public CTempldateHelper<I##OBJECT_NAME>										\
{																											\
public:																										\
	C##OBJECT_NAME##Helper() : CTempldateHelper<I##OBJECT_NAME>(IID_I##OBJECT_NAME,							\
		VER_I##OBJECT_NAME,MODULE_DLL_NAME,CREATE_FUNCTION_NAME) { }										\
};

### 3.访问数据库:通过ADO方式访问SQL Server2008数据库，引入ADO如下：
>#import "MSADO15.DLL" rename_namespace("ADOCG") rename("EOF","EndOfFile")
对数据的增删查改使用存储过程实现


# 先总结这些，很少写技术贴，要不要以文档的形式写技术贴^|^> 