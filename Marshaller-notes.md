* Why FireAllRulesCommand.AgendaFilter is annotated with @XmlAnyElement ?
    * https://stackoverflow.com/questions/9589772/jaxb-marshalling-purely-from-interfaces
* Why JaxbMarshaller doesn't need to add `JaxbListWrapper.class` to JAXBContext just like `CommandSerializationTest`?
    * `org.drools.core.runtime.rule.impl.FlatQueryResults` is added, where `JaxbListWrapper.class` is referenced so it's resolved by `JAXBContextImpl.getTypeInfoSet()` -> `RuntimeTypeInfoSetImpl(TypeInfoSetImpl<T,C,F,M>).add()`
```
	RuntimeTypeInfoSetImpl(TypeInfoSetImpl<T,C,F,M>).add(ClassInfoImpl<T,C,F,M>) line: 181	
	RuntimeModelBuilder(ModelBuilder<T,C,F,M>).getClassInfo(C, boolean, Locatable) line: 258	
	RuntimeModelBuilder.getClassInfo(Class, boolean, Locatable) line: 103	
	RuntimeModelBuilder.getClassInfo(Object, boolean, Locatable) line: 84	
	RuntimeModelBuilder(ModelBuilder<T,C,F,M>).getClassInfo(C, Locatable) line: 227	
	RuntimeModelBuilder.getClassInfo(Class, Locatable) line: 98	
	RuntimeModelBuilder.getClassInfo(Object, Locatable) line: 84	
	RuntimeModelBuilder(ModelBuilder<T,C,F,M>).getTypeInfo(T, Locatable) line: 375	
	RuntimeTypeRefImpl(TypeRefImpl<TypeT,ClassDeclT>).calcRef() line: 96	
	RuntimeTypeRefImpl(TypeRefImpl<TypeT,ClassDeclT>).getTarget() line: 73	
	RuntimeTypeRefImpl.getTarget() line: 62	
	RuntimeTypeRefImpl.getTarget() line: 55	
	ElementPropertyInfoImpl$1.get(int) line: 78	
	ElementPropertyInfoImpl$1.get(int) line: 76	
	AbstractList$Itr.next() line: 371	
	RuntimeModelBuilder(ModelBuilder<T,C,F,M>).getClassInfo(C, boolean, Locatable) line: 275	
	RuntimeModelBuilder.getClassInfo(Class, boolean, Locatable) line: 103	
	RuntimeModelBuilder.getClassInfo(Object, boolean, Locatable) line: 84	
	RuntimeModelBuilder(ModelBuilder<T,C,F,M>).getClassInfo(C, Locatable) line: 227	
	RuntimeModelBuilder.getClassInfo(Class, Locatable) line: 98	
	RuntimeModelBuilder.getClassInfo(Object, Locatable) line: 84	
	RuntimeModelBuilder(ModelBuilder<T,C,F,M>).getTypeInfo(T, Locatable) line: 375	
	RuntimeModelBuilder(ModelBuilder<T,C,F,M>).getTypeInfo(Ref<T,C>) line: 390	
	JAXBContextImpl.getTypeInfoSet() line: 465	
	JAXBContextImpl.<init>(JAXBContextImpl$JAXBContextBuilder) line: 303	
	JAXBContextImpl.<init>(JAXBContextImpl$JAXBContextBuilder, JAXBContextImpl$1) line: 139	
	JAXBContextImpl$JAXBContextBuilder.build() line: 1156	
	ContextFactory.createContext(Class[], Map<String,Object>) line: 165	
	NativeMethodAccessorImpl.invoke0(Method, Object, Object[]) line: not available [native method]	
	NativeMethodAccessorImpl.invoke(Object, Object[]) line: 62	
	DelegatingMethodAccessorImpl.invoke(Object, Object[]) line: 43	
	Method.invoke(Object, Object...) line: 566	
	ContextFinder.newInstance(Class[], Map, Class) line: 251	
	ContextFinder.newInstance(Class[], Map, String) line: 240	
	ContextFinder.find(Class<?>[], Map<String,?>) line: 363	
	JAXBContext.newInstance(Class<?>[], Map<String,?>) line: 691	
	JAXBContext.newInstance(Class<?>...) line: 632	
	JaxbMarshaller.buildMarshaller(Set<Class<?>>, ClassLoader) line: 451	
	JaxbMarshaller.<init>(Set<Class<?>>, ClassLoader) line: 437
```