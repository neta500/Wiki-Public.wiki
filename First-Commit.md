Welcome to the Wiki wiki!

code test

`template <class CompositeType, typename... Args>`
        `CompositeBuilder<CompositeBuilder<Parent>> composite(Args... args)`
        `{`
            `static_assert(!std::is_same<CompositeType, CompositeNodeType>::value, "Invalid NodeType");`
            `auto child = std::make_shared<CompositeType>((args)...);`
            `_node->AddChild(child);`
            `_tree->AddNode(child);`
            `return CompositeBuilder<CompositeBuilder<Parent>>(this,`
                `static_cast<CompositeType*>(child.get()), _tree);`
        `}`