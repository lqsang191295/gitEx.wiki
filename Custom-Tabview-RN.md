import * as React from 'react';
import { View, TouchableOpacity, StyleSheet, Animated, Image } from 'react-native';
import { TabView, SceneMap } from 'react-native-tab-view';
import { Resources } from '~/constants';

const FirstRoute = () => (
  <View style={[styles.container, { backgroundColor: '#ff4081' }]} />
);
const SecondRoute = () => (
  <View style={[styles.container, { backgroundColor: '#673ab7' }]} />
);

export default class TabViewExample extends React.Component {
  translateX = new Animated.Value(0);

  state = {
    index: 0,
    routes: [
      { key: 'first', title: 'First' },
      { key: 'second', title: 'Second' },
    ],
  };

  _handleIndexChange = index => this.setState({ index });

  _animation = type => {
    Animated.timing(this.translateX, {
      toValue: type,
      duration: 100,
      useNativeDriver: true,
    }).start();
  };

  _renderTabBar = props => {
    const { width } = props.layout;
    const { index } = props.navigationState;

    this._animation(width / 2 * (index));
    return (
      <View style={styles.tabBar}>
        <Animated.View
          style={{
            position: "absolute",
            width: "50%",
            bottom: 0,
            alignItems: 'center',
            transform: [
              {
                translateX: this.translateX
              }
            ]
          }}
        >
          <Image source={Resources.tickBoldIcon} style={{width: 10, height: 10}}/>
        </Animated.View>

        {props.navigationState.routes.map((route, i) => {
          return (
            <TouchableOpacity
              style={styles.tabItem}
              onPress={() => this.setState({ index: i })}
            >
              <Animated.Text style={{ color: 'red' }}>
                {route.title}
              </Animated.Text>
            </TouchableOpacity>
          );
        })}
      </View>
    );
  };

  _renderScene = SceneMap({
    first: FirstRoute,
    second: SecondRoute,
  });

  render() {
    return (
      <TabView
        navigationState={this.state}
        renderScene={this._renderScene}
        renderTabBar={this._renderTabBar}
        onIndexChange={this._handleIndexChange}
      />
    );
  }
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  tabBar: {
    flexDirection: 'row',
    paddingTop: 10,
  },
  tabItem: {
    flex: 1,
    alignItems: 'center',
    padding: 16,
    borderBottomColor: 'blue',
    borderBottomWidth: 2,
  },
});
