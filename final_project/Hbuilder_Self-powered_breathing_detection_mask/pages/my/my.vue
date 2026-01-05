<template>
    <view class="container">
        <!-- 放置图片的地方 -->
        <view class="avatar-section">
            <image src="/static/slipper/5.png" mode="aspectFill" class="avatar"></image>
        </view>

        <!-- 登录界面 -->
        <view class="login-section">
            <button class="login-btn" bindtap="handleLogin">手机号登录</button>
        </view>

        <!-- 功能列表 -->
        <view class="function-list">
            <view class="function-item" bindtap="navigateToFeedback">
                <image src="/icons/feedback.png" class="icon"></image>
                <text>建议反馈</text>
                <view class="arrow"></view>
            </view>
            <view class="function-item" bindtap="navigateToDataRecord">
                <image src="/icons/data.png" class="icon"></image>
                <text>数据记录</text>
                <view class="arrow"></view>
            </view>
            <view class="function-item" bindtap="navigateToMoreProducts">
                <image src="/icons/products.png" class="icon"></image>
                <text>更多产品</text>
                <view class="arrow"></view>
            </view>
            <view class="function-item" bindtap="navigateToPrivacyPolicy">
                <image src="/icons/privacy.png" class="icon"></image>
                <text>隐私协议</text>
                <view class="arrow"></view>
            </view>
            <view class="function-item" bindtap="navigateToCustomerService">
                <image src="/icons/customer-service.png" class="icon"></image>
                <text>客服联系</text>
                <view class="arrow"></view>
            </view>
        </view>
    </view>
</template>

<script>
export default {
    data() {
        return {};
    },
    methods: {
        // 处理登录
        handleLogin() {
            wx.login({
                success(res) {
                    if (res.code) {
                        // 这里可以发送 res.code 到后台换取 openId, sessionKey, unionId
                        wx.showToast({
                            title: '登录成功',
                            icon: 'success'
                        });
                    } else {
                        wx.showToast({
                            title: '登录失败',
                            icon: 'none'
                        });
                    }
                }
            });
        },

        // 导航到建议反馈页面
        navigateToFeedback() {
            wx.navigateTo({
                url: '/pages/index/index.vue'
            });
        },

        // 导航到数据记录页面
        navigateToDataRecord() {
            wx.navigateTo({
                url: '/pages/index/index'
            });
        },

        // 导航到更多产品页面
        navigateToMoreProducts() {
            wx.navigateTo({
                url: '/pages/index/index'
            });
        },

        // 导航到隐私协议页面
        navigateToPrivacyPolicy() {
            wx.navigateTo({
                url: '/pages/index/index'
            });
        },

        // 导航到客服联系页面
        navigateToCustomerService() {
            wx.navigateTo({
                url: '/pages/index/index'
            });
        }
    }
};
</script>

<style>
/* 整体容器 */
.container {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 20px;
    background-color: #f5f5f5; /* 背景颜色 */
}

/* 头像区域 */
.avatar-section {
    margin-bottom: 20px;
    margin-top: 30px;
    animation: fadeIn 0.8s ease-out; /* 淡入动画 */
}

.avatar {
    width: 120px;
    height: 120px;
    border-radius: 50%;
    box-shadow: 0 0 15px rgba(0, 0, 0, 0.1); /* 阴影效果 */
    border: 3px solid #fff; /* 白色边框 */
}

/* 登录区域 */
.login-section {
    margin-bottom: 30px;
}

.login-btn {
    background-color: #07c160;
    color: white;
    border-radius: 25px; /* 更大的圆角 */
    padding: 12px 30px;
    font-size: 16px;
    box-shadow: 0 5px 10px rgba(7, 193, 96, 0.3); /* 按钮阴影 */
    transition: all 0.3s ease; /* 过渡效果 */
}

.login-btn:hover {
    background-color: #05a853; /* 悬停颜色变化 */
    transform: translateY(-2px); /* 悬停上移效果 */
}

/* 功能列表 */
.function-list {
    width: 90%;
    border-radius: 20px;
    box-shadow: 0 0 20px rgba(0, 0, 0, 0.1);
    background-color: #fff; /* 白色背景 */
    overflow: hidden;
    animation: slideUp 0.8s ease-out; /* 上滑动画 */
}

.function-item {
    display: flex;
    align-items: center;
    padding: 18px 20px;
    border-bottom: 1px solid #eee;
    transition: all 0.3s ease; /* 过渡效果 */
}

.function-item:last-child {
    border-bottom: none;
}

.function-item:hover {
    background-color: #f9f9f9; /* 悬停背景颜色变化 */
}

.icon {
    width: 28px;
    height: 28px;
    margin-right: 15px;
}

/* 箭头图标 */
.arrow {
    width: 8px;
    height: 8px;
    border-top: 2px solid #999;
    border-right: 2px solid #999;
    transform: rotate(45deg);
    margin-left: auto;
}

/* 淡入动画 */
@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(-20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* 上滑动画 */
@keyframes slideUp {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0px);
    }
}
</style>